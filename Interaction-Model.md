Intent Schema:
{
  "intents": [
    {
      "intent": "MyColorIsIntent",
      "slots": [
        {
          "name": "Color",
          "type": "LIST_OF_COLORS"
        }
      ]
    },
    {
      "intent": "WhatsMyColorIntent",
      "slots": []
    }
  ]
}

Custom Slot Types:

LIST_OF_COLORS
red
green
blue
yellow

Sample Utterances:
MyColorIsIntent my color is {Color}
WhatsMyColorIntent whats my color
WhatsMyColorIntent what is my color