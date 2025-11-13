### **Root Cause Analysis of Supply Chain Delays**

#### **📌 Project Objective:**



The objective of this project is to analyze supply chain delays through an ETL (Extract, Transform, Load) and visualization pipeline. The focus is on identifying major delay contributors across warehouses, carriers, and product categories, and recommending optimizations to improve on-time delivery performance (>95%).



#### **📂 Project Structure:**

├── data/

│   ├── incom2024\_delay\_example\_dataset.csv   # Raw input data

│   ├── integrated\_supply\_chain\_final.csv     # ETL processed dataset

├── notebooks/

│   ├── Phase1\_ExtractTransform.ipynb         # Data extraction and transformation

│   ├── Phase3\_Analysis.ipynb                 # Statistical and regression analysis

├── visualization/

│   ├── Phase2\_D3JS\_Dashboard.html            # D3.js interactive dashboard

│   ├── assets/                               # CSS, JS, JSON configs

├── results/

│   ├── charts/                               # Exported charts (boxplot, bar chart, etc.)

│   ├── summary.pdf                           # Project report

└── README.md



#### **⚙️ Requirements:**



* Languages: Python, JavaScript



* Libraries: Pandas, NumPy, Matplotlib, Seaborn, D3.js



* Tools/Platforms: Google Colab, Visual Studio Code, GitHub



* Other: HTML, CSS, JSON, SVG



* Install dependencies with:

&nbsp;  pip install pandas numpy matplotlib seaborn



#### **▶️ How to Run the Project:**



* Clone the repository:

&nbsp;  git clone https://github.com/hrithikvel28/supply-chain-delay-analysis

&nbsp;  cd supply-chain-delay-analysis



* Open Phase1\_ExtractTransform.ipynb in Google Colab or Jupyter Notebook.



* Run the ETL pipeline to generate integrated\_supply\_chain\_final.csv.



* Open Phase 1 and Phase 3 to run Phase3.ipynb to perform delay analysis.



* For visualization:

&nbsp;  Open Phase2\_D3JS.html in a browser to view the interactive dashboard.



#### **📤 Output Format:**



* CSV: integrated\_supply\_chain\_final.csv (processed dataset with warehouse, carrier, and timing metrics).



* Charts: Bar chart, boxplot, pie chart, donut chart, stacked bar chart, histogram.



* KPIs: Delay distribution (early, on-time, delayed), warehouse efficiency, carrier performance, category impact.



* Report: Actionable recommendations based on regression and correlation analysis.



#### **🗒️ Notes:**



* Ensure incom2024\_delay\_example\_dataset.csv is placed in the data/ folder before running ETL.



* D3.js visualizations require a modern browser (Chrome/Edge).



* Use Colab for Python notebooks if dependencies are not available locally.





#### **📝 Important Note:**



* The warehouse and carrier data were simulated (randomized) due to lack of real external datasets.



* Delay labels were engineered (-1 = Early, 0 = On-time, 1 = Delayed).



* Results are for analytical demonstration purposes and should be validated with actual enterprise datasets.



#### **🔮 Future Improvements:**



* Replace simulated warehouse/carrier metrics with real-world supply chain data.



* Incorporate predictive modeling (e.g., Random Forest, XGBoost) for improved accuracy.



* Develop a real-time dashboard using Power BI/Streamlit for live monitoring.



* Integrate with cloud data pipelines (Azure Data Factory, AWS Glue) for scalability.





#### **👨‍💻 Author:**



Hrithik Vel B

Maheedhar M D



