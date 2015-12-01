# Test Session Suite 2

**Product Name:** UP Library Data Visualization Project

**Team Members:** Garrett Becker, Matt Hino, Shamus Murray

# Setup Information

1. Visit the github repository for the project: https://github.com/shamu11/UP-Library-Data-Visualization-Team-Project.

2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.

3. Unzip the file, 'UP-Library-Data-Visualization-Team-Project-master.zip' downloaded in the previous step at a location of your choice.

Note: In the remainder of this test suite, the unzip location shall be referred to as ‘~’.

# Tests

**Test Case Number:** NAK-2-00.

**Author:** Shamus Murray

**Name:** "Chart will change when filter is changed"

**Purpose:** When Successful the chart will adjust the accordingly to match the selected filter and this demonstrates the user's ability to filter the chart according to the desired data set.

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps:**

1. Open the Google Chrome Browser

2. From the browser, visit: ~/public/index.html

3. Click Drop-down window (below graph) and select "Confidence in Using Scholarly Information."

**Postcondition:** The browser displays shows a change in the Google Chart columns for the new confidence level data (Going from "Confidence in Writing a Thesis" to "Confidence in Using Scholarly Information."). Other elements of the webpage should remain the same. Affirm that the chart adjusts accordingly to match the desired filter by comparing to before the filter is applied to after the filter is applied in the two figures below. 

![](http://i.imgur.com/35ITpLt.png)
_Figure 2.00. How the visualization should look before completing test suite NAK-2-00._

![](http://i.imgur.com/7Shei6h.png)
_Figure 2.01. How the visualization should look after completing test suite NAK-2-00._

**Test Case Number:** NAK-2-01.

**Author:** Garrett Becker

**Name:** "Hovering displays data when filtering the chart"

**Purpose:** When successful, hovering over each bar will display the correct information for that specific filter where the user will see the following: the full name of each master level university and the exact value of the confidence currently filtered.

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer. The webpage has already been loaded and test NAK-2-00 has passed.

**Steps:**

1. Open the Google Chrome Browser

2. Type in the following url: ~/public/index.html

3. Affirm "Confidence in Using Scholarly Information" filter is selected in the drop-down.

4. Hover the mouse over the red "SMC" column. 

**Postcondition:** A small window ("tooltip") should appear next to the red "SMC" column detailing information for the correct confidence level selected in the dropdown (For this test is should be "Confidence in Using Scholarly Information"). See Figure 2.1 below for the expected display.

![](http://i.imgur.com/VaA96na.png)

_Figure 2.1. How the visualization should look after completing test suite NAK-2-01._