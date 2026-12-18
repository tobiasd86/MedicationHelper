# Medication helper

A large-print medication helper page that works on a phone, tablet or computer.

- **Today**: every dose by time, what to take now, and a big "I took it" button.
- **Add or change**: take a photo of a medicine label and the details are read into a form to check before saving, or type them in.
- **Print chart**: a weekly checkbox chart that can be saved and printed for the fridge.
- Refill warning when about a week of pills is left.

`index.html` is the whole app. It is hosted as a Claude artifact, which gives it:
shared saving between devices (`db`), photo label reading (`sample` with images),
and saving the printable chart (`downloads`). Opened anywhere else it still works,
but saves on that device only and photo reading is turned off.

Always follow the directions from the doctor or pharmacist. This is a reminder helper, not medical advice.
