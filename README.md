# OIBSIP_domain_taskno_1
oibsip internship projects are listed here first one is bmi calculator
import tkinter as tk
from tkinter import messagebox

# ----- BMI Calculation Function -----
def calculate_bmi():
    try:
        weight = float(entry_weight.get())
        height = float(entry_height.get())

        if weight <= 0 or height <= 0:
            raise ValueError("Inputs must be positive.")

        bmi = round(weight / (height ** 2), 2)
        result_label.config(text=f"Your BMI is: {bmi}")

        # Determine BMI Category
        if bmi < 18.5:
            category = "Underweight"
            color = "lightblue"
        elif 18.5 <= bmi < 24.9:
            category = "Normal weight"
            color = "lightgreen"
        elif 25 <= bmi < 29.9:
            category = "Overweight"
            color = "yellow"
        else:
            category = "Obesity"
            color = "orange"

        category_label.config(text=f"Category: {category}", bg=color)

    except ValueError as e:
        messagebox.showerror("Invalid input", "Please enter valid numbers for weight and height.")

# ----- GUI Setup -----
root = tk.Tk()
root.title("BMI Calculator")
root.geometry("350x300")
root.configure(bg="#f7f7f7")

title_label = tk.Label(root, text="BMI CALCULATOR", font=("Helvetica", 16, "bold"), bg="#f7f7f7", fg="#333")
title_label.pack(pady=15)

# Weight input
tk.Label(root, text="Enter weight (kg):", bg="#f7f7f7", fg="#555").pack()
entry_weight = tk.Entry(root, font=("Arial", 12))
entry_weight.pack(pady=5)

# Height input
tk.Label(root, text="Enter height (m):", bg="#f7f7f7", fg="#555").pack()
entry_height = tk.Entry(root, font=("Arial", 12))
entry_height.pack(pady=5)

# Calculate Button
calc_button = tk.Button(root, text="Calculate BMI", font=("Arial", 12), bg="#4CAF50", fg="white", command=calculate_bmi)
calc_button.pack(pady=10)

# Results
result_label = tk.Label(root, text="", font=("Arial", 14, "bold"), bg="#f7f7f7", fg="#333")
result_label.pack(pady=5)

category_label = tk.Label(root, text="", font=("Arial", 12), bg="#f7f7f7", fg="#000")
category_label.pack()

# Run the app
root.mainloop()
