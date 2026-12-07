# 🏠 Home Loan EMI Calculator with Prepayment

A free, lightweight guide and client-side reference for calculating home loan EMIs, testing lump-sum part-prepayments, and tracking how extra payments cut years off your mortgage tenure.

👉 **Live Calculator:** [Home Loan EMI Calculator with Prepayment](https://homepaymentcalculator.blogspot.com)

---

## 📐 How Home Loan Amortization & Prepayment Work

Banks front-load interest during the early years of a mortgage. On a ₹50 lakh loan at 8.5% for 20 years, nearly 80% of your first-year EMIs go toward interest rather than principal.

Standard monthly EMI is calculated using the reducing-balance formula:

$$EMI = \frac{P \times r \times (1 + r)^n}{(1 + r)^n - 1}$$

Where:
* **$P$** = Principal loan amount
* **$r$** = Monthly interest rate ($\text{Annual Rate} / 12 / 100$)
* **$n$** = Loan tenure in months

When you make a **part-prepayment**, 100% of that amount is deducted directly from $P$. Lowering $P$ early stops interest from compounding over the remaining years and shrinks your total payout.

---

## 🚀 Key Features & Scenarios Covered

* **🔒 100% Free & Browser-Based:** No signups, no logins, and no personal financial data stored.
* **📉 Tenure vs. EMI Reduction:** Compare keeping your EMI the same (to cut years off your loan) against lowering your monthly payment.
* **💰 Lump-Sum & Yearly Extra EMIs:** Test one-time prepayments (bonuses, tax refunds) or paying 1 extra EMI every year.
* **📊 Real-World Savings Breakdown:** See how timing changes your savings—paying ₹2 lakh in Year 2 saves nearly 8x more interest than paying the same ₹2 lakh in Year 15.
* **🏦 RBI Floating-Rate Friendly:** Built around Indian home loan norms where individual floating-rate borrowers face zero prepayment penalties.
* **📱 Mobile-First Layout:** Fast, responsive design that works cleanly on phones, tablets, and desktops.

---

## 📊 Sample Prepayment Impact (₹50 Lakh @ 8.5% for 20 Years)

| Prepayment Strategy | Approximate Interest Paid | Time Saved |
| :--- | :--- | :--- |
| **Regular EMI Only (₹43,391/mo)** | ₹54.14 lakh | 0 months |
| **1 Extra EMI Every Year** | ~₹43.5 lakh | ~3 years |
| **₹2 Lakh Lump Sum in Year 2** | ~₹46.2 lakh | ~2 years |
| **₹2 Lakh Lump Sum in Year 15** | ~₹53.0 lakh | ~5 months |

---

## 🛠️ Tech Stack

* **Frontend:** Semantic HTML5, Vanilla CSS3, ES6+ JavaScript
* **Hosting:** GitHub Pages & Blogger ([homepaymentcalculator.blogspot.com](https://homepaymentcalculator.blogspot.com))
* **SEO:** Structured JSON-LD Schema (`Article` / `WebApplication`), Open Graph metadata

--- 

## 💻 Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/home-loan-emi-calculator-with-prepayment.git

# 2. Navigate to the project folder
cd home-loan-emi-calculator-with-prepayment

# 3. Start a local server
python3 -m http.server 8000
