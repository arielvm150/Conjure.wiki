Conjure currently has 2 modes: custom and official.

# Custom Deck
Conjure gets all the file in the Cockatrice format (also one of the export options in [mtg.design](mtg.design)), uploads all of them to [imgbb](https://imgbb.com/) and creates a file for TTS.
All you need is a folder with all the contents of your deck and an API key from imgbb.
After you have that, copy the executable to the folder that contains the deck folder. The folder should look something like this:

 - EDH
	 - EDH
		 - Images
	 - EDH.xml
 - Conjure.exe

After that run the command:

    Conjure -set [INSERT FOLDER NAME] -key [INSERT API KEY]

And there you go. If you did everything correct, you should see a .json file, ready to be used in Tabletop Simulator.
I advise you to do all of this in the C:\Users\[USER]\Documents\My Games\Tabletop Simulator\Saves\Saved Objects folder, that way you won't even need to copy and paste the JSON file.

#### Custom Cardback

If you want your cards to have a custom cardback, all you need to do is add a "cardback.jpg" on the same folder of your XML file. Conjure will handle the rest.

# Official Deck

To use this mode, please have a .txt file with all the cards in your deck then use the command:

    Conjure -set [INSERT .txt FILE NAME] -mode 2

Conjure will then make a .json file using images from Scryfall for all cards in your deck

That's it, I hope you enjoy.
Happy conjuring.
