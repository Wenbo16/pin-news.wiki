Welcome to the pin-news wiki!
## Data Model

## API reference
## Recommendation Service

### Preference Model
* Topic - Sports, Finance...
* Source - CNN, BBC...
* Time - newest ...

#### Time Decay Model
* Topic based
* Based on user's clicks
* More weight on more recent activities
* Topic is associated with predict click probability
* All topics start with same probability
* If selected: p = (1 - w) * p + w * 1 (p is the weight of recent)
* if not selected: p = (1 - w) * p

## Click Log Processor
### How to collect user's clicks information?
* Log then analyzing later
* Real-time event

### Why we need this?
* Understand user's behavior
* Improve UI experience
* A/B Test
* Pre-load/Pre-fetch
* Future product

### Why using a separate processor?
* Click log processing is not necessarily a synchronized step
* We don't want to wait for processing the log, since click logs processing may be time consuming