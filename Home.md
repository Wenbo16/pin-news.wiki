Welcome to the pin-news wiki!
## Data Model

## API reference

## Preference Model
* Topic - Sports, Finance...
* Source - CNN, BBC...
* Time - newest ...

### Time Decay Model
* Topic based
* Based on user's clicks
* More weight on more recent activities
* Topic is associated with predict click probability
* All topics start with same probability
* If selected: p = (1 - w) * p + w * 1 (p is the weight of recent)
* if not selected: p = (1 - w) * p