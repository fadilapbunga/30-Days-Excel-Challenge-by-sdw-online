# 2️⃣3️⃣ Day 23: Dynamic array functions

## 📝 Table of Contents
  - [Identification Database](#identification-database)
  - [Identification Issues](#identification-issues)
  - [Solving Step / Analysis](#solving-step-or-analysis)
  - [Results Overview](#results-overview)

***

### <div align="center">Identification Database</ins></div>
📌 __Scenario:__  
You're helping an animal shelter in Canada analyze their adoption data.  
They want insights like common breeds, top-paying adopters, and more.  

✅ __Sheet: shelter_data__  
Columns include: Adoption ID, Animal Type,	Breed,	Age (Years),	Adoption Fee,	Adoption Date,	City,	Payment Method.
 <div align="center"><img width="1081" height="579" alt="image" src="https://github.com/user-attachments/assets/e3537da5-fee7-4162-a34b-3f46f5228dd4" /></ins></div>

***

### <div align="center">Identification Issues</ins></div>
🧪 __Tasks:__

1️⃣ List all unique animal types that were adopted.

2️⃣ Show the top 10 most expensive adoptions.

3️⃣ Filter for adoptions made in 'Toronto' using Credit Card.

4️⃣ Return the 15 most recent adoptions.

5️⃣ Extract only 'Animal Type' and 'Adoption Fee' columns.

6️⃣ Bonus: Use TAKE, DROP, CHOOSECOLS, CHOOSEROWS to create your own insights.

***

### <div align="center">Solving Step or Analysis</ins></div>

🔴 First, before we start, turn the sheet data on __shelter_data__ into __Table__ and it named __"Table1" (from (B2:H401)__

1️⃣ __All unique animal types__
- To find unique names for all animal types, we can use the __=UNIQUE__ formula in a __dynamic array__. Where the __Animal Types__ is on __B:B__ column. Use the formula below, with the array being the Animal Types column:
````excel
    = UNIQUE($B$2:$B$401)
 ````
<div align="center"><img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/6647d962-c328-4c28-9e5f-853f9f82133f" /></ins></div>

---

2️⃣ __Top 10 most expensive adoptions__
- To sort the most expensive adoptions, __a dynamic array__ we can use the __=SORTBY__ formula, which sorts data based on specific criteria and _sort_order_ -1 which means _Descending_, and __=TAKE__ formula, to return the columns or rows from array start to end and _row_ is 10 because we want to only take Top 10, as shown in the formula below, and
````excel
    =TAKE(SORTBY($B$2:$H$401$;E$2:$E$401$;-1);10)
 ````
<div align="center"><img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/8e48a29c-cb27-4fe8-8145-dc71f1470c84" /></ins></div>

---

3️⃣ __Adoptions made in 'Toronto' using Credit Card__
- To filter with two __dynamic array__ criteria conditions, the __=FILTER__ function can be used by combining criteria __AND (*)__ logic as shown in the formula below, where __City__ is on __G:G__ column and __Payment_Method__ is on __H:H__ column:
````excel
    = FILTER($B$2:$H$401$; ($G$2:$G$401 = "Toronto") * ($H$2:$H$401 = "Credit Card"))
 ````
<div align="center"><img width="1915" height="991" alt="image" src="https://github.com/user-attachments/assets/912aa7cc-502d-4672-8dbb-19f9b6f08a81" /></ins></div>


---

4️⃣ __The 15 most recent adoptions__
- To return the most recent adoption in __a dynamic array__, use combination formula from __=TAKE__ and __=SORTBY__
- Then take the 15 most recent data points using the __=TAKE__ formula as shown below, where row is __15__ because it is the first 15 from top to bottom, and the __=SORTBY__ formula, which sorts data based on the recent date and _sort_order_ -1 which means _Descending_
  
````excel
    =TAKE(SORTBY($B$2:$H$401$;$F$2:$F$401;-1);15)
 ````
<div align="center"><img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/9206ebb3-f691-4397-a51c-2cc3b4a8f39e" /></ins></div>

---
5️⃣ __Extract only 'Animal Type' and 'Adoption Fee' columns__
- To __dynamically__ extract the ‘Animal Types’ and ‘Adoption Fee’ columns into an array, use the __=CHOOSECOL__ formula as shown below, where the ‘Animal Types’ column is in column 2 and ‘Adoption Fee’ is in column 5.
````excel
    = TAKE($A$2:$H:$401;2;5)
 ````
<div align="center"><img width="1920" height="1017" alt="image" src="https://github.com/user-attachments/assets/8097f8d6-b9c4-42f9-95e2-506adf72e579" /></ins></div>


***

### <div align="center">Results Overview</ins></div>
This project demonstrates that complete and accurate data analysis can be achieved using fundamental Excel techniques, even without dynamic array support, highlighting strong problem-solving skills and adaptability to real-world tool limitations. Replicated modern Excel behaviors (FILTER, UNIQUE, TOP N) through legacy-compatible methods, ensuring analysis remained scalable and reliable.
