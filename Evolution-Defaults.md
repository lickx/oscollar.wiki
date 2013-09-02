How to set defaults for Evolution OpenCollars

Default Settings may be entered to the defaultsettings notecard manually; however, that could be extremely complicated, and errors would render the entries useless to the system. My best recommendation is to use this easy method.

    start with a "clean" collar - a blank defaultsettings card & all scripts reset.
        to reset all scripts, right-click on the collar & choose "Edit", then look for "Build" at the top of your viewer (NOT the editing window), click it once and scroll down to "Scripts," then over to "Reset Scripts" & click that once. Click "okay" in the pop-up window, and wait a bit - it can take a little while. Do this after saving a blank defaultsettings card in the collar. 
    wear or rez the collar
    use the menu or chat commands to set the settings that you wish to have as design defaults
    access the main menu by clicking the collar or <prefix>menu, click "Help/debug," then "Setting"
        alternatively, you can access the setting menu with <prefix>setting (no "s" at the end, that is a different command). 
    click "Cache Dump"
    copy the text sent to your local chat
    paste that text into the defaultsettings notecard
    designers: replace "User_" at the beginning of each line with "id_", where id = your collar design's identifier
        design id is located at the end of the collar's description, after the second tilde (~), and has one underscore (_) at it's end.
        this will label these settings as design defaults. 
    remove any "collar whispers:" from the copy & paste - those are just breaks where the text output was too long for one whisper.
    designers as a matter of decency and ethics, please ensure that you do NOT include any lines that have '_auth=' settings!
    save the defaultsettings notecard (the collar will update itself when done). 

    special note for designers: please be careful to not include settings such as locked status, prefix, owner lists, etc in your design defaults. 

    limitation: there is a hard 250 character limit on strings being read from the notecard. What that means is that any text following "User_" in the notecard, after the 250th character, will be dropped. This should only affect excessively long rlv lock and owner lists, currently - and I'm working on a viable solution. 

Textures

This is also a new feature for designers. You can now set textures to only be used by specified elements, by simply adding the element name to the texture's name + a tilde (~). EX: Ring~steel as a texture name, would prevent this texture from being used by any element other than "Ring," and would show "steel" as an option in the texture menu for only the Ring element.

More than one element may be indicated, with tildes between each. For instance, say that your collar has 4 elements: Base, Ring, Loop, and Strap. "Ring~Loop~steel" would set the steel texture to only be used by Ring & Loop, not by Base or Strap. Element names for this use are case-sensitive; Ring is not the same element as ring or rIng, where the script is concerned. 