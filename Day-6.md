

---

## 📅 Day 6 – Final Housing & Solving Overflow Issues

### 🛠️ Final Housing Assembly

Today was focused on completing the **final structure** of the BarBot:

* We **drilled holes into the body** and added screws to secure the different layers.
* **Wooden blocks were fixed below the acrylic sheets** to provide sturdy support and prevent sagging.
* With this, the **main assembly of the final housing was completed**.

![assembly of the body](https://lh3.googleusercontent.com/pw/AP1GczOwKW5bAPw0sfUiy-8gV5CKZlmWLoxnPw9MacKGpRdpt0dz_z6Z8j83FFPyEGwa9FONCoWr0dpbRQWbApig4ZBjXXGiSrRkSzBRR9vYMOmGerxXvw0BOFe86MizfcN9zALs5bVZZM3I4osi-nzrQZ3t=w1420-h1894-s-no?authuser=0)
![hot glueing the acrylic sheet where the ingredients container will go](https://lh3.googleusercontent.com/pw/AP1GczPTsQ1h3JWR-NNuGeL3nMstHcCUweXf0mdQgX-ZWwa7iQp2fEtL6gLXxxa-WLDHOX-8j8T2WjqA8g2Ryt8IY8sD2wp3goS0YmJ43JXmD8-XMRRwrZtfJTaiXHS8-3z0D4otOh415fy1DcLX7f0I9cJf=w1420-h1894-s-no?authuser=0)

---

### 🧪 Debugging Overflow: A Tough Challenge

After assembling the BarBot, we **encountered a critical issue**:

> The drinks were **overflowing**, even though the motors had stopped spinning.

#### What We Tried:

* Checked the code — it was correctly sending a stop signal to the motors.
* Attempted to **reverse the motors** to suck back liquid and stop the flow — but found they were **unidirectional and could not be reversed**.

![editing code to stop motors properly, it didn't work.](https://lh3.googleusercontent.com/pw/AP1GczOaheOwzMzE552mLDX5KbazlehGV0uc8tqfj2CCn1PH9CQeGhR9MyNImZuBp-mpGfMqpOxBgvrfBKhp4cqMXtxwPru1TFxVTYyto2UFT-R5y7uvdG1Rqw1rGXmdATXmNMT21JUOORrYgQ1KMRQZDjIF=w2842-h1894-s-no?authuser=0)

#### Root Cause:

After testing and mentor consultation, we discovered the real issue was **siphoning**. Liquid continued to flow due to gravity and the downward position of the containers relative to the output.

---

### 🧠 The Solution:

Since the motors couldn’t reverse to break the siphon effect, we implemented a **design change**:

* We **repositioned the ingredients containers below** the drink dispensing area.
* This new arrangement **uses gravity to our advantage**, preventing uncontrolled flow and overflow after motor stop.

---

### ✅ Summary

* ✔️ Final housing assembly completed with screws and wooden support blocks.
* ❌ Faced overflow issues due to siphoning.
* ⚙️ Tried motor reversal – failed due to hardware limitations.
* 💡 Final fix: repositioned ingredient containers below the nozzle level to counter siphoning via gravity.

---


