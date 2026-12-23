[![Shivansh Bagri, Co-founder of Khetvaani Technologies. A sound wave runs through fields of wheat at sunrise.](assets/fields.webp)](https://www.khetvaani.in/)

**नमस्ते, I’m Shivansh.** I lead product and engineering at [Khetvaani Technologies](https://www.khetvaani.in/). I want farmers to be able to describe a problem on their phone just as they would to a neighbour.

## OURRAS AI

I’m building an assistant that works offline in Hindi, Bhojpuri, Hinglish and English. Here’s one of the examples I use to test it.

> **“हमार धान के पत्ता पियर हो गइल बा।”**  
> The leaves on my rice plants are turning yellow.

A yellow leaf can have many causes. OURRAS asks whether the affected leaves are new or old, and whether the change covers a few plants or the whole field. The farmer can turn those observations into a short note to share with a local agricultural expert.

<details>
<summary><strong>See how I test the same observation in four languages</strong></summary>

| Language | Example input |
| --- | --- |
| Bhojpuri | हमार धान के पत्ता पियर हो गइल बा |
| Hindi | धान की पत्तियाँ पीली पड़ रही हैं। |
| Hinglish | Dhaan ke patte peele ho rahe hain |
| English | The leaves on my rice plants are turning yellow. |

All four examples reach the crop symptoms topic in the offline prototype. I check the topic and reply language separately. A field expert still needs to assess the cause.

</details>

### How it works

- **Python and scikit-learn** · I train a small classifier on words and character patterns so it can recognise different spellings.
- **JavaScript** · The browser runs the classifier locally and selects a prepared response from 12 topics.
- **Field tools** · Farmers can write a field note or estimate sale proceeds using their own weights, prices and costs.

### Help me test a local phrase

How would you describe those yellow leaves in your language? I’m especially interested in spellings people use in everyday messages.

[Share an example on GitHub](https://github.com/shivanshbagri8878-coder/shivanshbagri8878-coder/issues/new?title=Local%20wording%20for%20yellow%20rice%20leaves&body=Language%20or%20dialect%3A%20%0AHow%20I%20would%20say%20it%3A%20) · [Visit Khetvaani](https://www.khetvaani.in/)
