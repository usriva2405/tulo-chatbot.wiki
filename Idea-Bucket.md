This is to document the ideas which keep me awake!

*22nd Sep 2019, 0216 hrs*

## TRAINING DATA RESTRUCTURING
Current data is structured in a flat file as below -
1. question
2. question-category
3. answer-category
4. answer


This is OK for initial setup, however, in order to perform followups, better training, set lifespan per query, Add alternate responses etc., better structuring is required

The new proposed structuring would be as follows - 
1. category
    1. lang
    2. circumstance
        1. input_circumstance
        2. output_circumstance
            1. extent
    3. training_queries
    4. variables
        1. name
        2. type
        3. value
    5. responses
        1. text
        2. custom

### Description -
* **category** - this is the query category (earlier known as question category in version 1)

A category can have following aspects - 
* **circumstance** - These would define the flow of data from one category to another. Also would be used for follow-up questions
  * **input circumstance** - These would be used as foreign keys for follow up questions. if not present, it means a query is not a follow up question
  * **output circumstance** - These would be used as primary keys for follow up questions. if not present, it means a query does not have a follow up question.
    * **extent** - this marks for how many queries a follow up question is alive/ expected.
* **training_queries** - These would be the collection of queries expected for a category.
* **variables** - TBD. Not considered in first phase.
* **responses** - collection of types of responses out of which 1 would be returned, as given below - 
  * **text** - textual response - collection of text responses, out of which 1 would be returned.
  * **custom** - json response - custom response json, if required to be sent back.

## SAMPLE DATA OBJ
`lang = en-US
category = balance-inquiry
circumstance
  input_circumstance = 
  output_circumstance = balance-inquiry_followup
training_queries[] = What is my balance?, what is balance?, what is my wallet balance?
variables[0]
  name s = number_1
  type s = @def.number
  value s = $number1
  io_type s = @def.input
variables[1]
  name s = number_2
  type s = @def.number
  value s = $number2
  io_type s = @def.output
response[0]
  text[] = Your balance is $number2, Your wallet balance is $number2, You have $number2 in your account
  custom[] = 
response[1]
  text[] = Can I help you with anything else?, Anything else?, How can I help?
  custom[] = `

## SAMPLE DATA JSON
```json
{
  "lang": "en-US",
  "category": "balance-inquiry",
  "circumstance": {
    "input_circumstance": "",
    "output_circumstance": "balance-inquiry_followup"
  },
  "training_queries": [
    "What is my balance?",
    "what is balance?",
    "what is my wallet balance?"
  ],
  "variables": [
    {
      "name": "number_1",
      "type": "@def.number",
      "value": "$number1",
      "io_type": "@def.input"
    },
    {
      "name": "number_2",
      "type": "@def.number",
      "value": "$number2",
      "io_type": "@def.output"
    }
  ],
  "response": [
    {
      "text": [
        "Your balance is $number2",
        "Your wallet balance is $number2",
        "You have $number2 in your account"
      ],
      "custom": ""
    },
    {
      "text": [
        "Can I help you with anything else?",
        "Anything else?",
        "How can I help?"
      ],
      "custom": ""
    }
  ]
}
```