# ProcessLens screenshots

ProcessLens brings plant data and source records together for engineering review. This gallery follows a fictional transfer pump, P-101, through a planned shutdown. The screenshots come from local product and evidence views using synthetic fixtures.

## Follow the evidence on Canvas

![ProcessLens Canvas showing the fictional P-101 evidence cards and inspection workbook cells](screenshots/00-p101-evidence-canvas.png)

The board groups the current and reference operating windows, a prior work order, a matching lab result, and an inspection workbook around one question about the pump seal. Opening the workbook card shows its source range and the stored formula value in the inspector.

## Compare operating windows and source records

### Historian comparison

Drive-end vibration is **6.7 mm/s RMS** in the current fixture window and **2.9 mm/s RMS** in the reference window at comparable speed and throughput. The source view identifies the windows behind the comparison.

<details>
<summary>Open the historian source screenshot</summary>

![Synthetic historian record showing the two vibration window summaries](screenshots/02-historian-comparison.png)

</details>

### Maintenance work order

The prior work order records an earlier seal repair and links the before-and-after observations. The current inspection records a recurrence.

<details>
<summary>Open the work-order screenshot</summary>

![Synthetic work order recording an earlier pump seal repair](screenshots/03-maintenance-work-order.png)

</details>

### Matching lab result

The sample for the same transfer batch met the fixture moisture specification. The result supplies operating context, and the fixture leaves equipment causation unresolved.

<details>
<summary>Open the lab result screenshot</summary>

![Synthetic lab result QC-7001 for the same transfer batch](screenshots/04-matched-lab-result.png)

</details>

### Inspection workbook

The inspection opens the exact `Inspection!A2:H2` range in workbook revision `r001`, so a reviewer can inspect the cells used by the proposal.

<details>
<summary>Open the workbook screenshot</summary>

![ProcessLens inspection workbook view for revision r001 and cells A2 to H2](screenshots/05-inspection-workbook.png)

</details>

## Review the planned shutdown shortlist

![Synthetic shutdown shortlist with a proposed P-101 repair and separate holds and deferrals](screenshots/01-shutdown-shortlist.png)

The synthetic shortlist gives the single major-work slot to the P-101 seal repair. It keeps the tank’s unresolved operations review separate and defers the exchanger cleaning for capacity. Site staff would own the work authorization.

[Try the separate LENZ desktop demo](https://github.com/AJ3223/LENZ)
