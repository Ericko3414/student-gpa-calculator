# 🎓 Student GPA & Grade Calculator

A lightweight, fast, and responsive web application that helps university and college students calculate their **Semester/Cumulative GPA**, **Weighted Course Grades**, and **Required Final Exam Scores** across multiple international grading systems.

🌐 **Live Demo:** `https://<your-username>.github.io/student-gpa-calculator/`

---

## ✨ Features

* **🌍 Global University Grading Scales:** Built-in support for regional scales across **Africa** (Kenya 4.0, Nigeria 5.0, Ghana 4.0, South Africa, Uganda 5.0), **North America** (USA & Canada 4.0), **Europe** (UK Degree Classification, Germany 1.0–5.0), **Asia** (India 10.0 CGPA, China 4.0), and **Oceania** (Australia 7.0, New Zealand 9.0).
* **📊 Multiple Academic Tools:**
  * **GPA Calculator (`index.html`):** Add or remove courses dynamically with custom credit hours and automatic quality point computation.
  * **Weighted Grade Calculator (`weighted-grade.html`):** Calculate overall course grades based on assignment, CAT/midterm, and exam weights.
  * **Final Grade Calculator (`final-grade.html`):** Find out the exact score needed on your final exam to achieve your target grade.
* **⚡ Zero Dependencies:** Built with pure HTML5, CSS3, and Vanilla JavaScript for instant loading on both mobile and desktop browsers.
* **🔍 SEO & Search Ready:** Configured with semantic HTML, meta descriptions, `sitemap.xml`, and Google Search Console verification.

---

## 🗂️ Project Structure

```text
student-gpa-calculator/
├── index.html            # Main Global GPA Calculator
├── weighted-grade.html   # Weighted Course Grade Calculator
├── final-grade.html      # Final Exam Target Score Calculator
├── privacy.html          # Privacy Policy & Ad Disclosure
├── sitemap.xml           # XML Sitemap for Search Engines
└── README.md             # Project Documentation
```

---

## 🚀 How to Run or Deploy

### Run Locally
1. Clone or download this repository:
   ```bash
   https://github.com/Ericko3414/student-gpa-calculator/blob/main/README.md
   ```
2. Open `index.html` directly in any web browser (Chrome, Firefox, Safari, Edge).

### Deploy on GitHub Pages
1. Push your files to your `student-gpa-calculator` GitHub repository.
2. Go to **Settings > Pages** in your repository.
3. Under **Source**, select **Deploy from a branch**, choose `main` (root `/`), and click **Save**.
4. Your live site will be published at `https://<your-username>.github.io/student-gpa-calculator/`.

---

## 🧮 How GPA Is Calculated

$$\text{GPA} = \frac{\sum (\text{Course Credit Hours} \times \text{Grade Point Value})}{\sum \text{Total Credit Hours}}$$

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
