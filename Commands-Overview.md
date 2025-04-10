

## ⚙️ Commands Overview

This section provides an overview of all available commands in the bot. Each command allows users to interact with the bot in different ways, such as saving memes, adding keywords, and more. Below is a description of each command, along with examples of how to use them.

---

### 🔑 `!add_keyword`

**Description**: Adds a new keyword and its corresponding response to the bot for a specific server.

**Usage**: 
```
!add_keyword <keyword> <response>
```

**Example**:
```
!add_keyword hello "Hi there! How can I help you today?"
```

This will add the keyword **"hello"** and the response **"Hi there! How can I help you today?"** to the server. When a user types "hello", the bot will respond with that message.

---

### ❌ `!delete_keyword`

**Description**: Deletes a keyword from the bot's keyword list for the server.

**Usage**:
```
!delete_keyword <keyword>
```

**Example**:
```
!delete_keyword hello
```

This will delete the **"hello"** keyword, and the bot will no longer respond with the associated message.

---

### 📋 `!show_keywords`

**Description**: Displays all the keywords and their corresponding responses for the server.

**Usage**:
```
!show_keywords
```

**Example**:
```
!show_keywords
```

This will show a list of all the active keywords and responses for the current server.

---

### 🎮 `!random_meme`

**Description**: Sends a random meme from the server's saved meme collection.

**Usage**:
```
!random_meme
```

**Example**:
```
!random_meme
```

If there are saved memes in the server, the bot will randomly pick one and send it to the channel.

---

### 📥 `!save_meme`

**Description**: Saves an attached image as a meme in the server.

**Usage**:
```
!save_meme
```

**Example**:
```
!save_meme
```

If an image is attached to the message, the bot will save it as a meme in the server's designated image folder. Only valid image formats (JPEG, PNG, GIF) are allowed.

---

### 💬 `/presentacion` (Slash Command)

**Description**: The bot introduces itself with a friendly message.

**Usage**:
```
/presentacion
```

**Example**:
```
/presentacion
```

The bot will reply with an embedded message introducing itself, explaining what it does, and how users can interact with it.

---

### 🗣️ `!roast`

**Description**: Sends a random playful roast directed at a mentioned user.

**Usage**:
```
!roast <@user>
```

**Example**:
```
!roast @John
```

The bot will pick a random roast from the list and send it to the mentioned user.

---

### ✅ Next Steps

- [[Project Structure](https://github.com/Carame005/Carame005-DAM-DIGITALIZACION-PROYECTO--OPEN-SOURCE/wiki/Project-Structure)

---

