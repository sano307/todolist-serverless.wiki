# Architecture

![](http://www.plantuml.com/plantuml/png/VP1DQiCm48NtSuf1U-S0NPIaIIc5BW9jwI9aCR6LH21fWZKcXE93z0RzkLbFKbLni4IXsWZDUxnldgP1g9NEMOYNsL8jg6Q7WpKrYM6l06hBNHE7BuyANm7ZsRRaT9mix_6EH1_fb9JXq4vxGVN43LiJ1ADD9R67TDNifMMBwe7SfY45UUQSTzu8vtc3yXnqYqjcEse5JmRUP39HXTu5NLFGHIsSMwEzZCO-tt0WBawU72zkSc13GXiAUkHTklK0moQtbIDZ5S0g8wwnQirkBzKrhlAlML_Xzzixb3Ei6ZxwN-lvZvBf0-3o7FMiTJ9zGZ72okfjOlujlowjO-Pv_nWtwsJ_7pGHls2gVTCv-mC0)

# DynamoDB

## todolist

| partitionKey | sortKey | attribute |
| --- | --- | --- |
| userId | todoId | title, content, createdAt, updatedAt |