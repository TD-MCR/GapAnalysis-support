# Gap Analysis for Power BI – Support

This is the support page for the **Gap Analysis** custom visual for Power BI.

Gap Analysis draws a dot-and-bar chart comparing 2–3 groups on a shared numerical axis, with one row per category. The bar shows the gap between group 1 and group 2, coloured by direction.

## Get help or report a problem

[Open an issue](../../issues/new/choose) and choose **Bug report** or **Feature request**.

To help us fix a problem, please include:
- the visual's version (shown in the Visualizations pane when you hover over the visual's icon);
- where you saw it: Power BI Desktop, the Power BI service, or an embedded report;
- what you expected and what happened, with a screenshot if you can.

Please don't post confidential data. If a screenshot shows it, blur or crop it first.

## Using the visual

1. Add a field to **Y-Axis** for the rows (you can add more than one to build a hierarchy).
2. Add a field to **Gap Analysis Group** with 2–3 distinct values. If it has more, only the first three are shown. To combine the rest, use a Power BI group with **Include Other group**.
3. Add a measure to **Values**.

The gap is always measured between group 1 and group 2, in group order. Group 3, if present, is plotted as a dot but isn't part of the gap.
