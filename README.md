# Daily-Website-Traffic-Analyzer
import numpy as np
visitors = np.array([120, 135, 150, 160, 145, 155, 170, 180, 165, 158,
                     140, 130, 125, 175, 190])

print("Daily Website Visitors:", visitors)
mean_visitors = np.mean(visitors)
print("Average Visitors per Day:", mean_visitors)
median_visitors = np.median(visitors)
print("Median Visitors:", median_visitors)
values, counts = np.unique(visitors, return_counts=True)
mode_visitors = values[np.argmax(counts)]
print("Most Frequent Visitor Count (Mode):", mode_visitors)
variance = np.var(visitors)
print("Traffic Variance:", variance)
std_dev = np.std(visitors)
print("Standard Deviation:", std_dev)
print("Lowest Traffic Day:", np.min(visitors))
print("Highest Traffic Day:", np.max(visitors))
p25 = np.percentile(visitors, 25)
p50 = np.percentile(visitors, 50)
p75 = np.percentile(visitors, 75)

print("25th Percentile:", p25)
print("50th Percentile:", p50)
print("75th Percentile:", p75)
high_traffic = np.sum(visitors >= 160)
low_traffic = np.sum(visitors < 160)

print("High Traffic Days:", high_traffic)
print("Low Traffic Days:", low_traffic)

print("\n--- Website Traffic Analysis Report ---")
print("Mean:", mean_visitors)
print("Median:", median_visitors)
print("Mode:", mode_visitors)
print("Variance:", variance)
print("Std Dev:", std_dev)
print("Min:", np.min(visitors))
print("Max:", np.max(visitors))
