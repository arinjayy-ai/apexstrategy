# ApexStrategy — Product Requirements Document

Version: 0.1  
Status: Draft  
Product type: Independent motorsport analytics web application

## 1. Product vision

Build a reliable, accessible web application that helps users explore historical Formula 1 race situations and understand the trade-offs between alternative pit-stop strategies.

## 2. Target users

- Motorsport fans interested in race analysis
- University motorsport and engineering clubs
- Sim-racing leagues and strategy enthusiasts
- Students learning data science and simulation

## 3. User problem

Users need an accessible way to replay a historical race situation, compare strategy alternatives, and understand how assumptions about tyre pace and pit-lane loss affect estimated race time.

## 4. MVP user stories

1. As a user, I can select a supported historical race and inspect its session data.
2. As a user, I can replay a race up to a chosen lap without seeing future information in the decision state.
3. As a user, I can compare alternative pit-stop plans under explicit assumptions.
4. As a user, I can view lap-time forecasts alongside a simple baseline.
5. As a user, I can see uncertainty, data limitations, and reasons a strategy ranking may change.
6. As a user, I can access the deployed application without installing Python.
7. As a developer, I can reproduce the data pipeline and model evaluation using documented commands.

## 5. MVP scope

### Included

- Historical data ingestion
- Data validation and source provenance
- Lap-time baseline and evaluated ML model
- Deterministic strategy simulator
- Historical race replay
- Interactive strategy comparisons
- Public deployment, tests, and monitoring
- Technical documentation and model card

### Excluded from the initial release

- Official team telemetry or privileged data
- Guaranteed race-outcome predictions
- Automated real-world race-control decisions
- Paid subscriptions
- Native mobile applications
- Complex autonomous agents

Live-session features require a separate feasibility and data-permission review.

## 6. Model requirements

- Establish a simple baseline before introducing complex models.
- Split evaluation data by race, not randomly by individual laps.
- Use only information available at the simulated prediction time.
- Report MAE and RMSE in seconds.
- Inspect errors by circuit, compound, and stint where sample sizes permit.
- Evaluate uncertainty intervals before presenting them as calibrated.
- Record model version, data version, feature definitions, and limitations.

## 7. Product quality requirements

- Validate all API inputs.
- Provide clear error messages and graceful failure behaviour.
- Use automated unit, integration, and critical-path tests.
- Keep secrets out of source control.
- Monitor application errors and latency.
- Document deployment, data usage, and recovery procedures.
- Avoid collecting personal information unless required.

## 8. Success metrics

Initial targets, subject to validation:

- At least 10 external testers.
- At least 5 testers complete a strategy-analysis task and provide feedback.
- Forecast evaluation is reproducible on held-out races.
- The selected ML model is compared with a documented baseline.
- Critical user workflows pass automated tests.
- Public deployment has monitoring and a documented recovery procedure.

User engagement and model quality will be measured; neither will be assumed in advance.

## 9. Key risks

- Missing or inconsistent data
- Data-provider restrictions
- Tyre degradation confounded by fuel load, traffic, and driver pace
- Leakage from information that was not available at the decision time
- Strategy simulation assumptions that do not represent real race outcomes
- Hosting costs increasing with traffic

## 10. Initial release criteria

The MVP is ready for public beta when a user can select a supported historical session, inspect a past race state, compare valid strategy scenarios, understand the assumptions, and receive reliable results from the deployed application.

The release must also pass critical tests and document known limitations.
