 ## Students MarkList 

## About this table

This is my first Excel table for practicing data analytics. It records each student's ID, name, Physics score, Chemistry score, and total score.
 Table structure

| Student ID | Student Name | Physics | Chemistry | Total |

Use one row per student. Keep the headings in the first row, enter each student's ID and name, and put their subject scores in the Physics and Chemistry columns.

## How the total is calculated

The total is the sum of each student's Physics and Chemistry scores.

If the headings are in row 1 and the first student's scores are in row 2, enter this formula in cell E2:

`=SUM(C2:D2)`

Then fill the formula down the Total column for the other students. If you format the data as an Excel Table using **Insert > Table**, Excel can fill the formula down automatically.

For an Excel Table, the structured formula is:

`=SUM([@Physics]:[@Chemistry])`

## Steps in Excel

1. Enter these headings: `Student ID`, `Student Name`, `Physics`, `Chemistry`, and `Total`.
2. Enter each student's information on one row. Store the scores as numbers.
3. Select the data and choose **Insert > Table**. Confirm that **My table has headers** is selected.
4. Enter `=SUM(C2:D2)` in the first student's Total cell, or use the structured formula above in an Excel Table.
5. Check that the formula is applied to every student row.
