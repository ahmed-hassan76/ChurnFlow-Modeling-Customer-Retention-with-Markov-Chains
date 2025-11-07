# 📊 ChurnFlow: Modeling Customer Retention with Markov Chains

### 🧠 Overview
This project analyzes **customer churn behavior in the telecommunications industry** using a **Markov Model**.  
The goal is to model customer transitions between engagement states—such as **New**, **Active**, **Loyal**, and **Churned**—based on their **tenure** and **contract type**, and to estimate the probabilities of churn over time.

---

### 🧩 Project Description
Customer churn is a major challenge for telecom providers, as retaining existing customers is more cost-effective than acquiring new ones.  
This project uses a **Discrete-Time Markov Chain (DTMC)** to capture the sequential nature of customer behavior, providing insights into how customers progress through loyalty stages or exit the service.

---

### ⚙️ Methodology
1. **Dataset:** [Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)  
2. **Tools:** Python (Pandas, Matplotlib, Seaborn, Jupyter Notebook)
3. **Steps:**
   - Data cleaning and preprocessing (handling missing values, encoding categorical variables)
   - Input analysis (Tenure and Contract type)
   - Output analysis (Churn distribution and relationship)
   - Construction of Markov Model to estimate transition probabilities
   - Representation of results through a transition probability matrix and state stability analysis

---

### 📈 Key Results
- Customers with **month-to-month contracts** have the highest probability of churn (≈ 26–29%).  
- **Long-term contract customers** show higher loyalty and stability.  
- The **Churned** state acts as an **absorbing state**, confirming once customers leave, they rarely return.  
- The model effectively captures real-world customer lifecycle dynamics.

---

### 🧮 Technologies Used
- **Python**
- **Pandas**
- **Matplotlib / Seaborn**
- **Jupyter Notebook**

---

### 👥 Team Members
| Name | Student ID |
|------|-------------|
| **Ali Refaat** | 58-4020 |
| **Ahmed Hassan** | 58-0671 |
| **Omar Sherif** | 58-1335 |
| **Ziad Ekramy** | 58-6936 |

---

### 🏁 Conclusion
The Markov Model provided valuable insights into customer transitions and churn probabilities.  
It demonstrated that **contract type and tenure length** play critical roles in customer retention, helping telecom providers design data-driven strategies to minimize churn.
