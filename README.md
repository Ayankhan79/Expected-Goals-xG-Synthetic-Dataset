# ⚽ Expected Goals (xG) Synthetic Dataset

## 📌 Overview

This repository contains a **synthetically generated football (soccer) shot dataset** designed for building and experimenting with an **Expected Goals (xG) model**.

The dataset simulates real-world shot scenarios using spatial data, contextual features, and match conditions to estimate the probability of a shot resulting in a goal.

---

## 🎯 Objective

The purpose of this dataset is to:

* Understand how **shot quality** is evaluated in football analytics
* Build and train an **xG (Expected Goals) model**
* Practice **feature engineering, machine learning, and visualization**
* Simulate realistic match scenarios using data

---

## 📊 What is Expected Goals (xG)?

**Expected Goals (xG)** is a metric that estimates the probability of a shot becoming a goal based on various factors like:

* Distance from goal
* Angle of the shot
* Type of play
* Defensive pressure
* Goalkeeper positioning

Each shot is assigned a value between **0 and 1**:

* `0` → Very unlikely to score
* `1` → Almost certain goal

---

## 📁 Dataset Description

Each row in the dataset represents **one shot attempt**.

### 🔑 Features

#### 📍 Spatial Features

* **shot_x**
  X-coordinate of the shot location (0–100 scale)
  → Higher values = closer to goal

* **shot_y**
  Y-coordinate of the shot (0–68 scale)
  → Center (~34) gives better shooting angle

---

#### 🧤 Goalkeeper Features

* **gk_pos_x**
  Goalkeeper’s position along pitch length
  → Lower = GK closer to shooter

* **gk_pos_y**
  Goalkeeper’s lateral position
  → Indicates angle coverage

---

#### ⚽ Shot Characteristics

* **shot_body_part**
  Body part used for the shot

  * `foot`
  * `head`

* **shot_type**
  Type of play leading to the shot

  * `open_play` → Regular gameplay
  * `corner` → From corner kick
  * `free_kick` → From free kick
  * `penalty` → Penalty shot

---

#### 🧱 Defensive Context

* **defender_pressure**
  Number of defenders near the shooter
  → Higher value = more difficult shot

---

#### 🎯 Target Variable

* **goal**
  Outcome of the shot

  * `1` → Goal
  * `0` → Miss

---

## 🧠 Feature Engineering (Recommended)

To improve modeling, additional features can be derived:

* **shot_distance** → Distance from goal
* **shot_angle** → Angle to goal
* **gk_distance** → Distance between shooter and goalkeeper

These features significantly improve model performance.

---

## 🤖 Use Cases

This dataset can be used for:

* Building an **xG prediction model (Logistic Regression, ML models)**
* Performing **Exploratory Data Analysis (EDA)**
* Creating **shot maps and visualizations**
* Comparing shot quality across situations
* Learning **sports analytics fundamentals**

---

## ⚠️ Note

This dataset is **synthetic (artificially generated)** and designed for:

* Learning
* Experimentation
* Portfolio projects

It mimics real-world patterns but is not sourced from actual match data.

---

## 🚀 Future Improvements

Possible extensions:

* Add player information
* Include match context (time, scoreline)
* Build separate models for each shot type
* Create a dashboard for visualization

---

## 🧾 Summary

This project demonstrates:

* Understanding of football analytics concepts
* Ability to design structured datasets
* Application of machine learning to real-world problems

---

## ⭐ If you found this useful

Feel free to explore, modify, and build your own xG models!
