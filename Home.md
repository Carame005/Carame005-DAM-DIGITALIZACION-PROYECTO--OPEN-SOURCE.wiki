

## 🛠️ Getting Started

Welcome to the developer documentation for the Discord bot! This guide will help you set up the project locally so you can contribute or customize it.

---

### 📋 Requirements

Before you begin, make sure you have the following installed:

- Python **3.10+**
- Git (optional, but recommended)
- A Discord bot token ([[how to get one](https://discordpy.readthedocs.io/en/stable/discord.html)](https://discordpy.readthedocs.io/en/stable/discord.html))

---

### 🧪 Optional (but useful)

- [[Visual Studio Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)
- A virtual environment tool like `venv`, `virtualenv`, or `poetry`

---

### 🔄 Clone the Repository

```bash
git clone https://github.com/your-username/your-bot-repo.git
cd your-bot-repo
```

---

### 🧰 Create a Virtual Environment (optional but recommended)

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

---

### 📦 Install Dependencies

```bash
pip install -r requirements.txt
```

> If you don't have a `requirements.txt`, run:
> ```bash
> pip install -U discord.py
> ```

---

### 🔐 Configure the Bot Token

Create a file named `config.py` in the root of the project and add:

```python
# config.py
TOKEN = "YOUR_DISCORD_BOT_TOKEN"
BASE_PATH = "data"  # or wherever you want your data to be stored
```

> ⚠️ Never commit your token to a public repository.

---

### ▶️ Run the Bot

```bash
python bot.py
```

You should see something like:

```
Current script path: /your/path
Files in current directory: [...]
Contents of the 'cogs' folder: [...]
YourBot#1234 is now connected.
```

---

### ✅ Next Steps

- [[Project Structure](https://github.com/your-username/your-bot-repo/wiki/Project-Structure)](https://github.com/your-username/your-bot-repo/wiki/Project-Structure)
- [[Commands Overview](https://github.com/your-username/your-bot-repo/wiki/Commands-Overview)](https://github.com/your-username/your-bot-repo/wiki/Commands-Overview)

---

¿Quieres que te genere la siguiente página (`Project Structure`) también? Te la dejo lista para copiar y pegar.
