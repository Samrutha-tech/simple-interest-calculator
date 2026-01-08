# Simple Interest Calculator

## Description
This project calculates Simple Interest using the formula:

Simple Interest = (P × R × T) / 100

Where:
- P = Principal amount
- R = Rate of interest
- T = Time (in years)

## Example
If:
- Principal = 1000
- Rate = 5%
- Time = 2 years

Simple Interest = (1000 × 5 × 2) / 100 = 100

## Sample Code (Python)
```python
p = float(input("Enter principal: "))
r = float(input("Enter rate: "))
t = float(input("Enter time: "))

si = (p * r * t) / 100
print("Simple Interest =", si)
