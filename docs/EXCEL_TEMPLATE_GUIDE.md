# Excel Implementation Guide

## Sheet Structure

1. **Data Entry Sheet**  
   - Columns:  
     - Date of Rental  
     - Item ID  
     - Item Description  
     - Customer Name  
     - Rental Duration (days)  
     - Rental Fee  

2. **Inventory Sheet**  
   - Columns:  
     - Item ID  
     - Item Description  
     - Quantity Available  
     - Price per Item  

3. **Dashboard**  
   - Summary of rentals, revenue generated, and items available.

## Formulas

1. **Total Rental Fee Calculation**:  
   On the Data Entry Sheet, use:  
   `=Rental Duration * Price per Item`

2. **Total Revenue**:  
   On the Dashboard Sheet, use:  
   `=SUM(Data Entry Sheet!F:F)`  
   (Assuming Rental Fee is in column F)

3. **Available Inventory**:  
   On the Inventory Sheet, use:  
   `=Quantity Available - COUNTIF('Data Entry Sheet'!B:B, Inventory!A2)`  
   (Adjust Inventory!A2 to your relevant Item ID cell)

## Validation Rules

1. **Date of Rental**:  
   - Format: Date, must be in the past or today.
   
2. **Rental Duration**:  
   - Must be greater than 0, use data validation:  
   `=B2>0` (assuming B2 is the Rental Duration cell)

3. **Item ID**:  
   - Ensure that it exists in the Inventory Sheet using a dropdown list based on unique Item IDs.

## Dashboard Setup

1. **Charts**:  
   Include pie charts to represent revenue distribution and bar graphs for the number of rentals per item.

2. **Key Performance Indicators (KPIs)**:  
   Display:
   - Total Rentals  
   - Total Revenue  
   - Items with Low Stock  

3. **Dynamic Range Names**:  
   Use dynamic named ranges for ease in referencing ranges in charts and formulas.

## Conclusion

Following this guide will help in setting up a dynamic and functional Excel spreadsheet tailored for managing rental operations efficiently.