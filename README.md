Poke-TCGdex

Poke-TCGdex is a dynamic way to view your Pokémon Trading Card collection and help you complete the Pokédex Challenge! The Pokédex challenge is a popular challenge for Pokémon Trading Card Collectors for both low-budget beginners and veterans. The concept for the challenge is simple: to collect one card of each Pokémon. Poke-TCGdex is unique in that it allows the user to view their collection exactly as they would see it in their binder. This allows you to get started organizing your collection even if you have not bought a binder for it yet.

The three primary interactions are flipping the pages, adding a card to the binder, and uploading your own image to replace the image in the binder. Clicking the arrows on either side of the binder will flip the page forward or backward, respectively. This was important to make the binder more immersive, like you are actually flipping the pages. It works by tracking the page number using a variable each time an arrow is clicked and adding the class "flip" to the current page, which applies a rotate transformation to it. To add a card to the binder, you simply need to click on the pocket labeled with the Pokémon you want to add. This adds that pocket to the class "cardImg", which removes the text and has a specific image tied to that pocket when it gets the "cardImg" class. Clicking on the card after it is added to the binder opens a popover that enlarges the card's image and the text on the pocket as well as displays three buttons. The "Remove Card" button removes the "cardImg" class to take out the card again. On the popover there is also an "Upload Image" Button. This allows the user to upload an image from their device to replace the default image. When the card is clicked, that pocket is stored as "currentPocket," which is used to let the uploaded image replace the image being used by "currentPocket."

I used Visual Studio code for writing the code and Google Sheets to help organize and collect data.

I used pixels as a measurement as little as possible, implemented phone and tablet compatibility and tested various window sizes and mobile devices as I was developing the code to make sure the project was accessible across devices.

My project is deeply connected to Lev Manovich’s concept of cultural interfaces as
discussed in The Language of New Media. Manovich describes cultural interfaces as the way
that computers allow us to interact with cultural data, like film or books, or in my case, Pokémon
cards. He talks about how the use of these cultural mediums alongside human-computer
interfaces (HCI) has created a unique way for us to interact with machines as their use of
design elements dictated a lot of the design elements we use in computer interfaces. My project
aims to use cultural interfaces by pulling from the elements of design used in the culture of
trading card collecting to inspire a unique and captivating interface for collections cataloging.

I used Google Gemini to help debug.

Credits:
https://youtu.be/73Pnj4MfhzI?si=Vsf0Gcy_UtyTPtkU
https://youtu.be/0kD6ff2J3BQ?si=SyN5Wtrw6Y7wVlns
https://www.etsy.com/listing/1791376450/xy-base-set-pokemon-binder-wexact-number
Images created by The Pokémon Company
