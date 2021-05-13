## The following agent strategies are implemented in ASAM

|Market /ancillary service            |Timing                         |Quantity                       |Pricing                                                                                                                         |
|-------------------------------------|-------------------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
|Day-ahead market                     |- at gate closure              |- all                          |- srmc                                                                                                                          |
|Intra-day market                     |- instantanous                 |- small random<br /> - all operational<br /> - all operational + conditional  startstop|- srmc +/-1<br /> - marginal orderbook strategy<br /> - marginal_order_book_strategy_+_startstop_+_partial_call                    |
|Redispatch market / mechanism        |- instantanous                 |- small random<br /> - all operational<br /> - all operational + startstop<br /> - not offered + startstop|- srmc<br /> - opportunity mark-up<br /> - ramping mark-up<br /> - double-score mark-up<br /> - start-stop mark-up<br /> - partial-call mark_up<br /> - all mark-ups|
|Balancing energy market              |- at gate closure              |- available ramp               |- srmc                                                                                                                          |
|Imbalance market / mechansims        |- instantanous<br /> - impatience curve|- all<br /> - small random<br /> - impatience curve|- market_order_strategy<br /> - marginal orderbook strategy <br />- impatience curve                                                        |

## Detailed strategy description
A detailed description of the strategies of market party agents in ASAM can be found in this [preprint](https://www.researchgate.net/publication/351548505_Ancillary_Services_Acquisition_Model_heuristic_agent_strategies) 

## Illustration of a market parties ramping mark-up
![Illustration ramp risk](https://github.com/AncillaryServicesAcquisitionModel/ASAM/blob/main/doc/img/ramp%20risk.png)

