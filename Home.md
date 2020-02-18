# Project Expert - AAGC

## Requirement Overview of AAGC

- The factory manufacture metal glass for construction
- 100% project based, which means it is all make to order by project
- Management need to control project costing, profitability
- Project need to ensure that required products are delivered to construction site on the timely manner
- Factory need to ensure that it an fullfill the needs of the project
- Production Lines has capability of routing based on product BOM
- Both material cost and labor cost incurred on the project can be monitored and reflected on the project costing reports
- Customer Payment Planning, based on contract/agreement.

## Scenario:
- A new project "AAA" is open for bidding, AAGC will propose the biding @ 10,000,000 baht, consisting of,
  - Design service
  - Materials
    - MTO-MO Products = 10,000 pieces of windows
      - 1 windows BOM consist of 1 frame + 1 glass
      - 2 work station, 1) COMPOSE and 2) FINISHING
    - MTS-PO Products = 1000 fire alarm
  - Installation service
    - Windows
    - Fire Alarm
- Product Duration = 3 months (design, produce, install)

## Sample Execution Steps

### Project Duration

- 1/M1
  - Create Project Biding
    - Add Components which consist of service and prodct
    - Add other labor, other material
    - See the estimated revenue/cost/profit.
  - Confirm Biding and create Quotation (multiple times)
- 5/M1
  - Quotation is confirmed as Sales Order
  - Create Invoice Planning, i.e., 3 installments for Design / Production / Installation

## Windows Explaination

[[Project Bids]]

## Learning Points
- There is no relation between Product Bid's labor & material quantity, right? We will just create product and set the relation in Analytic Plan tab.

## Questions
- From Project, how to trigger MO or PO?
- How to plan for material 
- Why the Quotation generated from Project, don't have same amount as Project Bid?