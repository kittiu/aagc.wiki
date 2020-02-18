# Project Expert - AAGC

The factory manufacture metal glass for construction with 100% project based, which means it is all make to order by project.

## Requirement Overview of AAGC

- Management need to control project costing, profitability
- Project need the way to communicate tasks and progress withing the project
- Project also need to ensure that required products are delivered to construction site on the timely manner
- Factory need to ensure that it can fulfill the needs of the project, on the timely manner
- Factory has the good way to schedule the production
- The Production Lines has capability of manage work station and routing based on product BOM
- Both material cost and labor cost incurred on the project can be monitored and reflected on the project costing reports
- Customer Invoice/Payment Planning, based on contract/agreement.

## Scenario:
- A new project "AAA" is open for bidding, AAGC will propose the biding @ 10,000,000 baht, consisting of,
  - Design service
  - Materials
    - MTO-MO Products = 10,000 pieces of windows
      - 1 windows BOM consist of 1 frame + 1 glass
      - 2 workstations, 1) COMPOSE and 2) FINISHING
    - MTO-PO Products = 1000 fire alarm
  - Installation service
    - Windows Installation
    - Fire Alarm Installation
- Product Duration = 3 months (design, produce, install)

## Sample Execution Steps

- Project bidding
  - Create Project Biding
    - Add Bidding Components which consist of service and products
    - Add other labor, other material
    - See the estimated revenue/cost/profit
    - Manually create the project and reference it to this Bidding
  - Confirm Biding and create Quotation (multiple times)
- Sales / invoice plan
  - Quotation is confirmed as Sales Order
  - Create Invoice Planning, i.e., 3 installments for Design / Production / Installation
  - Later on the finance personnel will keep track of the installments
- Project Kickoff
  - Project kick off, PM detail the WBS (sub projects and tasks)
  - Engineers can focus on the Engineering Detailed Design, and prepare project BOM's and working procedure (work centers instructions)
- Project Planning
  - PM schedule plan for all required Resources (on each sub project, create Resources manually ???)
  - MO(s) and PO(s) will be auto created from the confirmed "Resources", based on procurement rules.
  - Back to factory, operations can view MO and PO schedule through the Calendar view (?? any better way to manage and schedule the plan ??)
- Procured Materials
  - For Buy items, the 1,000 Fire Alarms arrived into Factory/Stock
  - For Manufacture items, the 10,000 Glass Windows, is produced into Factory/FG
  - Make manual "Internal Transfer" to transfer all of the to Onsite location
  - Onsite location, they operate another manual "Internal Transfer" in order to stock request the fire alarm.
  - During all these times, the Time Sheet will be used to log all cost related to labour
- Project Costing Reports
  - Earned Value -- ??? what is the description of this. i.e., what is the main data used ???
  - Work In Progress Statement -- ???
  - Project Cost and Revenue -- ???
  - Non Aggregated Measurement -- ??? is this being used ?

## Learning Points
- There is no relation between Product Bid's labor & material quantity, right? We will just create product and set the relation in Analytic Plan tab.

## Questions
- From Project, how to trigger MO or PO?
- How to plan for material 
- Why the Quotation generated from Project, don't have same amount as Project Bid?