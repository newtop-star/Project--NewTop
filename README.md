<div align="center">

# 🔐 Project NewTop

### Free Lua & LuaU Obfuscator for Roblox Developers

[![Launch App](https://img.shields.io/badge/🚀%20Launch%20App-Live-brightgreen?style=for-the-badge)](https://project.newtop.qzz.io)
[![Free to Use](https://img.shields.io/badge/💸%20Price-Free-blue?style=for-the-badge)](#)
[![No Install](https://img.shields.io/badge/📦%20Install-None%20Required-orange?style=for-the-badge)](#)
[![Discord Login](https://img.shields.io/badge/🎮%20Login-Discord-7289DA?style=for-the-badge)](#)

**Paste your script → Pick a protection level → Get unreadable (but fully functional) code in seconds.**

[🚀 Open App](project.newtop.qzz.io) · [📖 How It Works](#-how-it-works) · [🛡️ Protection Levels](#%EF%B8%8F-protection-levels) · [🔌 API Docs](#-api)

</div>

---

## ✨ What is Project NewTop?

**Project NewTop** is a free, browser-based obfuscator built specifically for **Roblox Lua and LuaU** developers. No downloads, no installs, no credit card — just paste your script and protect it instantly.

```lua
-- 📝 Your original script
local function getSecret()
  local key = "my_private_api_key"
  return key
end
print(getSecret())
```

```lua
-- 🔒 Obfuscated output (Strong preset)
--[[Project NewTop | Strong]]
return(function(...) local _0x4f2a={0x1a3b%(0x44c*0x832);
"\89\112\106\80\71\112\110\115\118\54"; -0xF1878+0x133E851;}
local _0x7c1={function(_0xa) return _0x4f2a[_0xa+1] end} ...
end)(getfenv and getfenv() or _ENV,...)
```

> ✅ Runs identically to the original — just impossible to read.

---

## 📖 How It Works

**Three steps. No account needed to try it.**

| Step | Action | Details |
|------|--------|---------|
| **1️⃣** | **Paste or upload your script** | Type directly, paste from clipboard, or upload a `.lua` file up to **500 KB** |
| **2️⃣** | **Choose a protection level** | Pick from four presets — from lightweight minification to full VM obfuscation |
| **3️⃣** | **Copy or download the result** | Instant output — copy it anywhere or download as `Obfuscated_RandomString.lua` |

---

## 🛡️ Protection Levels

> Every preset produces code that **runs identically** to the original — just impossible to read.

<table>
  <thead>
    <tr>
      <th>Level</th>
      <th>Features</th>
      <th>Best For</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>⚡ <b>Minify</b></td>
      <td>Removes whitespace, comments & renames vars to short names</td>
      <td>Smallest output size, fast loading</td>
    </tr>
    <tr>
      <td>🔓 <b>Weak</b></td>
      <td>Minification + variable & function name scrambling</td>
      <td>Quick deterrence, light scripts</td>
    </tr>
    <tr>
      <td>🔐 <b>Medium</b></td>
      <td>String encryption, constant obfuscation via math expressions</td>
      <td>Solid everyday protection</td>
    </tr>
    <tr>
      <td>🔒 <b>Strong ⭐ Recommended</b></td>
      <td>Full VM layer, encrypted strings, math-encoded constants, anti-tamper checks</td>
      <td>Public distribution, serious projects</td>
    </tr>
  </tbody>
</table>

---

## ⚙️ Features

| Feature | Description |
|---------|-------------|
| 🔒 **String Encryption** | Every string literal is encrypted and only decrypted at runtime — static analysis reveals nothing |
| ⚙️ **Virtual Machine** | Strong preset compiles your script into bytecode for a custom VM — decompilers produce useless output |
| 🛡️ **Anti-Tamper** | Built-in integrity checks detect modification attempts and crash the script before it can be reverse engineered |
| 📁 **File Upload & Download** | Upload `.lua` files directly, download the obfuscated result — no copy-paste needed |
| ⚡ **Fast Processing** | Results in seconds, even for large scripts up to **500 KB** |
| 🆓 **Free to Use** | Log in with Discord and start obfuscating immediately at no cost |
| 🔑 **API Access** | Integrate obfuscation into your own pipeline with a simple REST API — free key included |
| 🎲 **Earn Free Coins** | Complete social tasks and daily offers to earn coins for upgrades and custom API keys |

---

## 🔌 API

> Every account comes with a **free API key**. Send a POST request — get back protected code. No extra setup.

**Endpoint:**
```
POST /api/obfuscate
```

**Request:**
```json
// Headers
X-Api-Key: Free_YourKeyHere
Content-Type: application/json

// Body
{
  "code": "print('hello world')",
  "preset": "Strong"
}
```

**Response:**
```json
// ✅ Success
{
  "success": true,
  "result": "--[[Project NewTop]] return(function(...)..."
}

// ❌ Rate limit hit
{
  "error": "Rate limit exceeded (3 req/min)."
}
```

**Rate Limits:**

| Key Type | Limit |
|----------|-------|
| 🆓 Free | 3 req/min |
| ⭐ Premium | 100 req/min |
| 🔧 Custom | Set your own |

---

## 🚀 Get Started

1. **Go to** [Project NewTop](project.newtop.qzz.io)
3. **Log in** with Discord
4. **Paste your script**, pick a preset, and hit obfuscate
5. **Copy or download** your protected code

> 💡 No install. No credit card. No setup. Just protection.

---

## 🔍 Compatibility

- ✅ Lua 5.1
- ✅ LuaU
- ✅ Roblox executor scripts
- ✅ Roblox FE scripts
- ✅ Large scripts up to 500 KB

---

<div align="center">

**© 2026 Project NewTop** · Free Lua & LuaU Obfuscator for Roblox

[![Launch App](https://img.shields.io/badge/🔐%20Protect%20Your%20Scripts%20Now-Launch%20App-brightgreen?style=for-the-badge)](https://project.newtop.qzz.io)

</div>
