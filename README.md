# app.py
# Darkpokx360 - PRO single-file Flask app (local knowledge + optional OpenAI)
from flask import Flask, g, render_template_string, request, redirect, url_for, session, jsonify, Response
import sqlite3, os, datetime, random, secrets

# optional: install werkzeug for password hashing, openai for advanced answers
try:
    from werkzeug.security import generate_password_hash, check_password_hash
    HAS_WERKZEUG = True
except Exception:
    HAS_WERKZEUG = False
    def generate_password_hash(p): return p
    def check_password_hash(h, p): return h == p

OPENAI_AVAILABLE = False
try:
    import openai
    OPENAI_AVAILABLE = True
    OPENAI_KEY = os.environ.get("OPENAI_API_KEY")
    if OPENAI_KEY:
        openai.api_key = OPENAI_KEY
    else:
        OPENAI_AVAILABLE = False
except Exception:
    OPENAI_AVAILABLE = False

APP_SECRET = os.environ.get("DARKPOKX360_SECRET") or secrets.token_hex(16)
DB_FILE = "darkpokx360_pro.db"
PORT = int(os.environ.get("PORT", 5000))

app = Flask(__name__)
app.secret_key = APP_SECRET
app.config['JSON_SORT_KEYS'] = False

# -------------------------
# Small built-in seed (extendable)
# -------------------------
INITIAL_SEED = {
  "math":[
    {"level":"CI","q":"Combien fait 1 + 1 ?","a":"2"},
    {"level":"College","q":"Résous: 2x + 5 = 17","a":"x = 6"},
    {"level":"Lycee","q":"Développe: (x+2)(x-3)","a":"x^2 - x - 6"}
  ],
  "francais":[
    {"level":"CP","q":"Donne une phrase simple.","a":"Je joue."},
    {"level":"Lycee","q":"Définition de métaphore?","a":"Figure de style qui compare sans 'comme'."}
  ],
  "anglais":[
    {"level":"CI","q":"Bonjour en anglais ?","a":"Hello"}
  ],
  "physique":[
    {"level":"College","q":"Formule vitesse moyenne ?","a":"v = distance / temps"}
  ],
  "pc":[
    {"level":"College","q":"Qu'est un algorithme ?","a":"Suite d'instructions pour résoudre un problème."}
  ],
  "svt":[
    {"level":"College","q":"Qu'est la photosynthèse ?","a":"Processus par lequel les plantes transforment la lumière en énergie."}
  ],
  "histoire":[
    {"level":"College","q":"Date Révolution française ?","a":"1789"}
  ],
  "geographie":[
    {"level":"College","q":"Cite 5 fleuves","a":"Nil, Amazone, Mississippi, Yangzi, Danube"}
  ],
  "espagnol":[
    {"level":"CI","q":"Merci en espagnol ?","a":"Gracias"}
  ],
  "arabe":[
    {"level":"CI","q":"Bonjour en arabe ?","a":"Salam / مرحبا"}
  ]
}

# -------------------------
# DB helpers
# -------------------------
def get_db():
    db = getattr(g, "_db", None)
    if db is None:
        must_init = not os.path.exists(DB_FILE)
        db = g._db = sqlite3.connect(DB_FILE)
        db.row_factory = sqlite3.Row
        if must_init:
            init_db(db)
    return db

def init_db(conn):
    c = conn.cursor()
    c.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE,
            password_hash TEXT,
            created_at TIMESTAMP
        )
    """)
    c.execute("""
        CREATE TABLE IF NOT EXISTS knowledge (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            subject TEXT,
            level TEXT,
            question TEXT,
            answer TEXT
        )
    """)
    c.execute("""
        CREATE TABLE IF NOT EXISTS saved_exercises (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            subject TEXT,
            level TEXT,
            question TEXT,
            solution TEXT,
            created_at TIMESTAMP
        )
    """)
    c.execute("""
        CREATE TABLE IF NOT EXISTS progress (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            subject TEXT,
            correct INTEGER DEFAULT 0,
            total INTEGER DEFAULT 0,
            last_practice TIMESTAMP
        )
    """)
    conn.commit()
    # seed initial knowledge
    for subj_key, qas in INITIAL_SEED.items():
        for qa in qas:
            c.execute("INSERT INTO knowledge (subject, level, question, answer) VALUES (?,?,?,?)",
                      (subj_key, qa.get("level",""), qa.get("q",""), qa.get("a","")))
    conn.commit()

@app.teardown_appcontext
def close_db(exc):
    db = getattr(g, "_db", None)
    if db is not None:
        db.close()

# -------------------------
# Simple hybrid IA helpers
# -------------------------
def normalize(s):
    if not s: return ""
    return "".join(ch for ch in s.lower() if ch.isalnum() or ch.isspace())

def search_local(query, subject=None, limit=20):
    q = normalize(query)
    conn = get_db(); c = conn.cursor()
    if subject:
        rows = c.execute("SELECT subject,level,question,answer FROM knowledge WHERE subject=?", (subject,)).fetchall()
    else:
        rows = c.execute("SELECT subject,level,question,answer FROM knowledge").fetchall()
    hits=[]
    for r in rows:
        if q in normalize(r["question"]) or q in normalize(r["answer"]):
            hits.append(dict(r))
        else:
            for token in q.split():
                if token and token in normalize(r["question"]):
                    hits.append(dict(r)); break
    return hits[:limit]

def ask_openai(prompt):
    if not OPENAI_AVAILABLE: return None
    try:
        resp = openai.ChatCompletion.create(
            model="gpt-4o-mini",
            messages=[{"role":"system","content":"Tu es un assistant pédagogique."},{"role":"user","content":prompt}],
            max_tokens=600, temperature=0.2
        )
        return resp.choices[0].message.content.strip()
    except Exception as e:
        print("OpenAI error:", e)
        return None

def hybrid_answer(query, subject=None):
    hits = search_local(query, subject, limit=6)
    if hits:
        out = []
        for h in hits[:4]:
            out.append(f"[{h['subject']}-{h.get('level','')}] {h['question']} → {h['answer']}")
        return {"source":"local", "answer":"\n\n".join(out)}
    # ask OpenAI if available
    if OPENAI_AVAILABLE:
        ai = ask_openai(f"Répond brièvement (scolaire) : {query} (matière: {subject})")
        if ai:
            return {"source":"openai", "answer":ai}
    # fallback generic
    return {"source":"fallback", "answer":"Désolé, je n'ai pas de réponse exacte dans la base locale. Essaie une autre formulation."}

# -------------------------
# Small templates (Tailwind CDN)
# -------------------------
INDEX_HTML = """
<!doctype html><html lang='fr'><head><meta charset='utf-8'><meta name='viewport' content='width=device-width,initial-scale=1'><title>Darkpokx360</title><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100 min-h-screen'><div class='max-w-5xl mx-auto p-4'><header class='flex justify-between items-center mb-4'><div><h1 class='text-3xl text-sky-300 font-semibold'>Darkpokx360</h1><p class='text-sm text-slate-300'>Assistant pédagogique</p></div><nav class='space-x-3'><a href='/darkpokx360/subjects' class='text-slate-200'>Matières</a><a href='/darkpokx360/assistant' class='text-slate-200'>Assistant</a><a href='/darkpokx360/quiz' class='text-slate-200'>Quiz</a><a href='/darkpokx360/admin' class='text-slate-200'>Admin</a></nav></header><main class='grid grid-cols-1 md:grid-cols-3 gap-4'><section class='md:col-span-2 bg-white/5 p-4 rounded'><h2 class='text-xl text-sky-200'>Bienvenue</h2><p class='text-slate-300'>Pose une question, explore les matières ou crée un quiz.</p><form action='/darkpokx360/assistant' method='get' class='mt-3'><label class='text-sm text-slate-300'>Matière (optionnel)</label><select name='subject' class='w-full p-2 rounded bg-white/5 mb-2'><option value=''>Toutes</option>{% for k,v in subjects %}<option value='{{k}}'>{{v}}</option>{% endfor %}</select><input name='q' class='w-full p-2 rounded bg-white/5' placeholder='Ex: Résous 2x + 5 = 17'><div class='pt-2'><button class='px-4 py-2 bg-sky-500 rounded'>Poser</button></div></form></section><aside class='bg-white/5 p-4 rounded'><h3 class='text-lg text-sky-200'>Raccourcis</h3><ul class='text-sm text-slate-300 mt-2'><li><a href='/darkpokx360/subjects' class='underline'>Voir matières</a></li><li><a href='/darkpokx360/quiz' class='underline'>Lancer quiz</a></li></ul></aside></main><footer class='mt-6 text-center text-slate-400'>Darkpokx360 • Local demo</footer></div></body></html>
"""

SUBJECTS_HTML = """<!doctype html><html lang='fr'><head><meta charset='utf-8'><meta name='viewport' content='width=device-width,initial-scale=1'><title>Matières</title><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100 min-h-screen'><div class='max-w-5xl mx-auto p-4'><a href='/darkpokx360' class='text-sky-200 underline'>← Retour</a><h1 class='text-3xl text-sky-300 mt-2'>Matières</h1><div class='grid grid-cols-1 md:grid-cols-2 gap-4 mt-4'>{% for k,v in subjects %}<a href='/darkpokx360/subject/{{k}}' class='block p-4 bg-white/5 rounded hover:bg-white/6'><h3 class='text-xl text-sky-200'>{{v}}</h3></a>{% endfor %}</div></div></body></html>"""

ASSISTANT_HTML = """<!doctype html><html lang='fr'><head><meta charset='utf-8'><meta name='viewport' content='width=device-width,initial-scale=1'><title>Assistant</title><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100 min-h-screen'><div class='max-w-4xl mx-auto p-4'><a href='/darkpokx360' class='text-sky-200 underline'>← Retour</a><h1 class='text-2xl text-sky-300 mt-2'>Assistant</h1><form method='GET' action='/darkpokx360/assistant' class='mt-3'><label class='text-sm text-slate-300'>Matière (optionnel)</label><select name='subject' class='p-2 rounded bg-white/5 w-full'><option value=''>Toutes</option>{% for k,v in subjects %}<option value='{{k}}' {% if subject==k %}selected{% endif %}>{{v}}</option>{% endfor %}</select><label class='text-sm text-slate-300 mt-2'>Question</label><input name='q' value='{{q|default("")}}' placeholder='Pose ta question...' class='p-2 rounded bg-white/5 w-full'/><div class='pt-2'><button class='px-4 py-2 bg-sky-500 rounded'>Demander</button></div></form>{% if answer %}<div class='mt-4 bg-white/5 p-4 rounded'><h3 class='text-sky-200'>Réponse (source: {{source}})</h3><pre class='whitespace-pre-wrap text-sm mt-2'>{{answer}}</pre></div>{% endif %}</div></body></html>"""

# -------------------------
# Frontend routes
# -------------------------
@app.route("/")
def root():
    return redirect(url_for("home"))

@app.route("/darkpokx360")
def home():
    subjects = [(k, k.capitalize()) for k in INITIAL_SEED.keys()]
    return render_template_string(INDEX_HTML, subjects=subjects)

@app.route("/darkpokx360/subjects")
def subjects_page():
    subjects = [(k, k.capitalize()) for k in INITIAL_SEED.keys()]
    return render_template_string(SUBJECTS_HTML, subjects=subjects)

@app.route("/darkpokx360/subject/<subj_key>")
def subject_page(subj_key):
    conn = get_db(); c = conn.cursor()
    rows = c.execute("SELECT level,question,answer FROM knowledge WHERE subject=?", (subj_key,)).fetchall()
    qas = [{"level": r["level"], "question": r["question"], "answer": r["answer"]} for r in rows]
    return render_template_string("""<html><head><meta charset="utf-8"><title>{{title}}</title><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100 min-h-screen'><div class='max-w-4xl mx-auto p-4'><a href='/darkpokx360/subjects' class='text-sky-200 underline'>← Retour</a><h1 class='text-2xl text-sky-300 mt-2'>{{title}}</h1><div class='mt-4 bg-white/5 p-4 rounded'>{% if qas %}{% for q in qas %}<div class='mb-3'><div class='text-sm text-slate-300'>[{{q.level}}]</div><div class='font-medium'>{{q.question}}</div><div class='text-sm text-slate-200 mt-1'>Réponse: {{q.answer}}</div></div><hr/>{% endfor %}{% else %}<div class='text-sm text-slate-300'>Aucune donnée.</div>{% endif %}</div></div></body></html>""", title=subj_key.capitalize(), qas=qas)

@app.route("/darkpokx360/assistant", methods=["GET"])
def assistant_page():
    q = request.args.get("q","").strip()
    subject = request.args.get("subject","").strip()
    answer = None; source = None
    if q:
        res = hybrid_answer(q, subject if subject else None)
        answer = res["answer"]; source = res["source"]
    subjects = [(k, k.capitalize()) for k in INITIAL_SEED.keys()]
    return render_template_string(ASSISTANT_HTML, q=q, subject=subject, subjects=subjects, answer=answer, source=source)

@app.route("/darkpokx360/quiz", methods=["GET","POST"])
def quiz():
    if request.method == "GET":
        subjects = [(k, k.capitalize()) for k in INITIAL_SEED.keys()]
        return render_template_string("""<html><head><meta charset="utf-8"><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100 min-h-screen'><div class='max-w-4xl mx-auto p-4'><a href='/darkpokx360' class='text-sky-200 underline'>← Retour</a><h1 class='text-2xl text-sky-300 mt-2'>Quiz</h1><form method='POST' action='/darkpokx360/quiz'><label class='text-sm text-slate-300'>Matière</label><select name='subject' class='p-2 rounded bg-white/5 w-full'><option value=\"\">Toutes</option>{% for k,v in subjects %}<option value='{{k}}'>{{v}}</option>{% endfor %}</select><label class='text-sm text-slate-300 mt-2'>Nombre</label><input name='count' value='5' type='number' min='1' max='20' class='p-2 rounded bg-white/5 w-full'/><div class='pt-2'><button class='px-4 py-2 bg-sky-500 rounded'>Lancer</button></div></form></div></body></html>""", subjects=subjects)
    subject = request.form.get("subject","").strip()
    count = int(request.form.get("count",5))
    conn = get_db(); c = conn.cursor()
    rows = c.execute("SELECT question,answer,level FROM knowledge WHERE subject=?",(subject,)).fetchall() if subject else c.execute("SELECT question,answer,level FROM knowledge").fetchall()
    pool = [dict(r) for r in rows]
    if not pool: return redirect(url_for("quiz"))
    random.shuffle(pool); questions = pool[:min(count,len(pool))]
    session['quiz'] = questions
    # render simple quiz
    html = "<html><head><meta charset='utf-8'><script src='https://cdn.tailwindcss.com'></script></head><body class='bg-gradient-to-br from-slate-900 to-sky-900 text-slate-100'><div class='max-w-4xl mx-auto p-4'><form method='POST' action='/darkpokx360/quiz_submit'>"
    for i,q in enumerate(questions):
        html += f"<div class='bg-white/5 p-3 rounded mb-3'><div class='text-sm text-slate-300'>Q{i+1} [{q.get('level','')}]</div><div class='font-medium'>{q['question']}</div><input name='a{i}' class='p-2 rounded bg-white/5 w-full mt-2'/></div>"
    html += "<button class='px-4 py-2 bg-sky-500 rounded'>Terminer</button></form></div></body></html>"
    return html

@app.route("/darkpokx360/quiz_submit", methods=["POST"])
def quiz_submit():
    quizq = session.get('quiz', []); score = 0; total = len(quizq)
    for i,q in enumerate(quizq):
        user_ans = request.form.get(f"a{i}","").strip().lower(); correct = q.get('answer','').strip().lower()
        ok = False
        if user_ans and (user_ans == correct or user_ans in correct or correct in user_ans): ok = True
        else:
            try:
                if float(user_ans) == float(correct): ok = True
            except: pass
        if ok: score += 1
    session.pop('quiz', None)
    return render_template_string("<html><body><h2>Quiz terminé</h2><div>Score: {{s}} / {{t}}</div><p><a href='/darkpokx360/quiz'>Recommencer</a></p></body></html>", s=score, t=total)

# -------------------------
# Admin & API endpoints
# -------------------------
@app.route("/darkpokx360/admin")
def admin_page():
    return render_template_string("<html><body><h2>Admin</h2><form method='POST' action='/darkpokx360/admin/import_seed'><button>Importer seed</button></form><form method='POST' action='/darkpokx360/admin/generate_bulk'><input name='per_subject' value='100'/><button>Générer bulk</button></form></body></html>")

@app.route("/darkpokx360/admin/import_seed", methods=["POST"])
def admin_import_seed():
    conn = get_db(); c = conn.cursor(); added = 0
    for subj, qas in INITIAL_SEED.items():
        for qa in qas:
            exists = c.execute("SELECT 1 FROM knowledge WHERE subject=? AND question=?", (subj, qa.get("q",""))).fetchone()
            if not exists:
                c.execute("INSERT INTO knowledge (subject, level, question, answer) VALUES (?,?,?,?)", (subj, qa.get("level",""), qa.get("q",""), qa.get("a","")))
                added += 1
    conn.commit()
    return f"Seed importée: {added} ajoutés."

@app.route("/darkpokx360/admin/generate_bulk", methods=["POST"])
def admin_generate_bulk():
    per = int(request.form.get("per_subject",50))
    templates = {"math":["Donne un exercice sur les fractions niveau {lvl}","Résous: {a}x + {b} = {c}"], "francais":["Donne une phrase niveau {lvl}"], "anglais":["Traduire: Hello niveau {lvl}"]}
    levels = ["CI","CP","CE1","CE2","CM1","CM2","College","Lycee","Universite"]
    conn = get_db(); c = conn.cursor(); added = 0
    for subj in templates:
        for i in range(per):
            lvl = random.choice(levels)
            a = {"a":random.randint(1,5),"b":random.randint(1,10),"c":random.randint(6,30),"lvl":lvl}
            q = random.choice(templates[subj]).format(**a)
            exists = c.execute("SELECT 1 FROM knowledge WHERE subject=? AND question=?", (subj, q)).fetchone()
            if not exists:
                c.execute("INSERT INTO knowledge (subject, level, question, answer) VALUES (?,?,?,?)", (subj, lvl, q, "Réponse exemple"))
                added += 1
    conn.commit()
    return f"Généré: {added} éléments."

@app.route("/darkpokx360/examples")
def examples():
    conn = get_db(); c = conn.cursor()
    rows = c.execute("SELECT subject,level,question,answer FROM knowledge LIMIT 500").fetchall()
    out = [dict(r) for r in rows]
    return jsonify(out)

@app.route("/darkpokx360/save_exercise", methods=["POST"])
def save_exercise():
    if 'username' not in session:
        return redirect(url_for("login"))
    subj = request.form.get("subject",""); level = request.form.get("level",""); q = request.form.get("question",""); sol = request.form.get("solution","")
    conn = get_db(); c = conn.cursor()
    row = c.execute("SELECT id FROM users WHERE username=?", (session['username'],)).fetchone()
    if not row: return "Utilisateur introuvable",400
    uid = row["id"]
    c.execute("INSERT INTO saved_exercises (user_id,subject,level,question,solution,created_at) VALUES (?,?,?,?,?,?)",(uid,subj,level,q,sol,datetime.datetime.utcnow()))
    conn.commit()
    return redirect(url_for("profile"))

# Minimal auth (register/login/profile)
@app.route("/darkpokx360/register", methods=["GET","POST"])
def register():
    if request.method == "POST":
        u = request.form.get("username","").strip(); p = request.form.get("password","").strip()
        if not u or not p: return "Nom et mot de passe requis",400
        conn = get_db(); c = conn.cursor()
        try:
            ph = generate_password_hash(p) if HAS_WERKZEUG else p
            c.execute("INSERT INTO users (username,password_hash,created_at) VALUES (?,?,?)",(u,ph,datetime.datetime.utcnow()))
            conn.commit(); session['username']=u; return redirect(url_for("home"))
        except:
            return "Nom déjà utilisé",400
    return render_template_string("<form method='POST'><input name='username'/><input name='password'/><button>Créer</button></form>")

@app.route("/darkpokx360/login", methods=["GET","POST"])
def login():
    if request.method == "POST":
        u = request.form.get("username","").strip(); p = request.form.get("password","").strip()
        conn = get_db(); c = conn.cursor()
        r = c.execute("SELECT id,password_hash FROM users WHERE username=?", (u,)).fetchone()
        if r:
            ok = check_password_hash(r["password_hash"], p) if HAS_WERKZEU# Darkpokx360
