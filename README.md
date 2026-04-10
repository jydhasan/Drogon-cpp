# Drogon-cpp
নিচে তোমার জন্য একটা **complete `README.md` (Drogon Setup Guide)** দিলাম — তুমি এটা GitHub repo তে রেখে future setup এর জন্য ব্যবহার করতে পারবে 👍

---

````md
# 🚀 Drogon Framework Setup Guide (Ubuntu 22 / WSL)

This guide explains how to install, build, and run the **Drogon C++ Web Framework** on Ubuntu 22 or WSL.

---

## 📌 Requirements

Before starting, install required dependencies:

```bash
sudo apt update
sudo apt install -y git cmake g++ libjsoncpp-dev uuid-dev libssl-dev zlib1g-dev
````

---

## 📥 Step 1: Install Drogon

Clone the official repository:

```bash
git clone https://github.com/drogonframework/drogon.git
cd drogon
git submodule update --init
```

---

## ⚙️ Step 2: Build Drogon

```bash
mkdir build
cd build
cmake ..
make -j$(nproc)
```

---

## 📦 Step 3: Install Drogon System-wide

```bash
sudo make install
```

Verify installation:

```bash
drogon_ctl version
```

---

## 🚀 Step 4: Create a New Project

```bash
drogon_ctl create project my_project
cd my_project
```

---

## 🛠️ Step 5: Build Your Project

```bash
mkdir build
cd build
cmake ..
make
```

---

## ▶️ Step 6: Run Your Server

```bash
./my_project
```

Default server runs on:

```
http://localhost:8848
```

---

## ✍️ Step 7: Add Simple Route (Example)

Edit `main.cc`:

```cpp
#include <drogon/drogon.h>

int main() {
    drogon::app().addListener("0.0.0.0", 8848);

    drogon::app().registerHandler(
        "/",
        [](const drogon::HttpRequestPtr &req,
           std::function<void (const drogon::HttpResponsePtr &)> &&callback)
        {
            auto resp = drogon::HttpResponse::newHttpResponse();
            resp->setBody("Hello Drogon 🚀 Server is Running!");
            callback(resp);
        });

    drogon::app().run();
    return 0;
}
```

---

## 🔁 Build After Code Change

Whenever you modify code:

```bash
make
./my_project
```

---

## 🌐 Test in Browser

```
http://localhost:8848/
```

---

## 🧠 Common Issues

### ❌ 404 Not Found

👉 No route defined
✔ Fix: add `registerHandler`

---

### ❌ g++ not found

```bash
sudo apt install g++
```

---

### ❌ Port already in use

```bash
sudo lsof -i :8848
kill -9 <PID>
```

---

## ⚡ Optional Enhancements

Install extra features:

```bash
sudo apt install libpq-dev libmariadb-dev libsqlite3-dev
```

---

## 💡 Notes

* Recommended to use WSL2 for best performance
* Keep projects inside Linux home directory (`~/project`)
* Use `cmake + make` workflow for all builds

---

## 🔥 Author

Setup guide for Drogon C++ Web Framework

```

---

