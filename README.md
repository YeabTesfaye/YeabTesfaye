<p align="center">
  <a href="https://github.com/YeabTesfaye/stockpilot">
    <img src="./assets/header.svg" width="100%" alt="Yeabisera Tesefaye, application security for web, API and AI agents. I break in, I prove it, then I fix it in code. StockPilot: 117 of 117 attacks got in, and after the fix 0 of 117." />
  </a>
</p>

<p align="center">
  <a href="mailto:hereisyeab@gmail.com"><img src="./assets/email.svg" height="44" alt="Email hereisyeab@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/yeab-tesefaye"><img src="./assets/linkedin.svg" height="44" alt="LinkedIn" /></a>
</p>

Hi, I'm Yeab 👋🏽 By day I'm a senior cyber security analyst in Addis Ababa. I also build full-stack and mobile apps, so when I find a hole, I can write the fix.

Those dots are real. Each one is an attempt by one company to reach another company's data in [StockPilot](https://github.com/YeabTesfaye/stockpilot), my own test app.

## 🗂️ Case files

| Target | How it broke | How it ended |
| --- | --- | --- |
| [**stockpilot**](https://github.com/YeabTesfaye/stockpilot)<br>Inventory app | One company could reach another's data, **117 of 117** tries | Postgres row-level security. Retested: **0 of 117** |
| [**vulnagent**](https://github.com/YeabTesfaye/vulnagent)<br>AI support agent | **5** LLM attacks reproduced, including on a real local model | Defended in code, then attacked again |
| [**crapi-pentest-report**](https://github.com/YeabTesfaye/crapi-pentest-report)<br>OWASP crAPI | **12** API findings, each with a CVSS score and exploit script | A full client-style report with code-level fixes |

**And two I built:** [**pipewarden**](https://github.com/YeabTesfaye/pipewarden) runs 6 security checks in CI and gives one clear pass or fail. [**ledgerly**](https://github.com/YeabTesfaye/ledgerly) is a shared expense app in React Native and Go, with its security mapped to OWASP MASVS.

## 🐛 Can you spot the bug?

You have to be logged in to call this. So what's wrong with it?

```python
@app.get("/invoices/{invoice_id}")
def get_invoice(
    invoice_id: int,
    user: User = Depends(current_user),
    db: Session = Depends(get_db),
):
    return db.get(Invoice, invoice_id)
```

<details>
<summary><b>Show the attack and the fix</b></summary>

<br>

It checks **who you are**, but never **what you own**. Log in, change `/invoices/41` to `/invoices/42`, and you're reading someone else's invoice. This is broken object level authorization, number 1 in the OWASP API Security Top 10.

```python
    invoice = db.scalar(
        select(Invoice).where(
            Invoice.id == invoice_id,
            Invoice.company_id == user.company_id,
        )
    )
    if invoice is None:
        raise HTTPException(status_code=404)
    return invoice
```

It returns 404, not 403, so an attacker can't learn which invoices exist.

Found it before you clicked? [Say hi](mailto:hereisyeab@gmail.com?subject=I%20found%20the%20bug), we'll get along.

</details>

## 🧰 Toolbox

**Break:** Burp Suite, Semgrep, OWASP ZAP, Trivy, gitleaks

**Build:**

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ts,py,go,nextjs,react,fastapi,nodejs,tailwind,postgres,redis,docker,githubactions,linux" alt="TypeScript, Python, Go, Next.js, React, FastAPI, Node.js, Tailwind, PostgreSQL, Redis, Docker, GitHub Actions, Linux" />
  </a>
</p>
