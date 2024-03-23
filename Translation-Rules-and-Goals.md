This project is only focused on an English translation at this time. Translating into a single language is an immense amount of work, especially with our team size, so we're working within this scope with no current consideration to future languages at this time.

As we're small and need all the help we can get, we don't tend to vet that a person is capable of translating. We've received translations from people where English isn't their primary language and what's saved is a little rough around the edges. We're looking for clean, concise and grammatically correct wording in the English language that respects the original translation. It's advised to leave off any "flare" you might want to put into your translation and keep true to the original text's intent.

As there isn't a vetting process, when you're starting out, we provide you with "suggestion" access in Weblate. This means you're able to update a string and click "Suggest", which then flags the string to others who have "approver" access. They can either choose to approve or modify your translation and then save the string, which will then make it live in the next update. The approval process we have here gives us a little bit more quality control than we had previously. As our team is slim, it could take some time for your suggestion to be approved. These aren't reviewed at any sort of cadence - it's more when the approvers are available and willing as reviewing takes a lot of time to make sure the original Japanese and what you're suggesting match up.

When translating, it's important to make sure things like proper names, locations, items, etc. are consistent everywhere. This means you will commonly need to search Weblate for an existing string to make sure the naming is the same. For example, if you were to strictly use Google Translate to look up "上やくそう", you might get back something like "Looks like it's going to be good", which is a very strange translation. This is actually an item that we have a word for, which is "Strong Medicine". Use Weblate profusely if you aren't sure.

Primarily, we lean towards using existing DQ localization terms rather than making up our own wherever possible. We'll look at what previous DQ games have called things and tend to use the verbiage from the latest released game. This is also why you might see things change occasionally when a new DQ game is released and the official localization teams use a word that is different from what we had come up with. We aren't trying to re-invent the wheel. What is unique about DQX specifically though is that there are many monsters and items that are not in the mainline games, so we do tend to have to get creative sometimes.

If you've proven yourself not to require much editing to your translations (thus making the approver's job easier), we'll consider removing "suggest" and promoting your access to "save" so that your changes are final.

When you're translating, here are some common things to look out for:

- Line length: Make sure you're staying within the line restrictions. Check the [string rules](https://github.com/dqx-translation-project/dqx_translations/wiki/String-Rules) to make sure you're adhering to these rules
- Locations/NPC-accurate names: Don't use literal translations. Search Weblate!
- Leading/trailing spaces: Look for the red rectangle in Weblate, which is the symbol for an extra space being detected
- Extra line returns: Make sure the last line in your translation doesn't have a line return
- Proper punctuation, capitalization and **SPELLING!**: Watch your usage of commas
- Consistent capitalization. If you're going to capitalize a noun (like an important item) that is consistent throughout the story, consistently capitalize it
- Consistent use of "..."
  - JRPGs love their use of "pauses" or trailing ellipsis. Although the source text may use it, don't go overboard. Ideally, we'd have a set number of ellipsis for pauses everywhere, but this has not currently been enforced.
  - If you're going to use them, keep the number of ellipsis the same. Always default to three "...". Don't change between "...", "..", "....".
  - Add a space after the ellipsis. Don't connect the next word with the ellipsis.
    - ✔️ "I guess I'll just... do it."
    - ❌ "I guess I'll just...do it."
  - _Usually_, shorter is sweeter. There's no need to fill in all three lines by being overly verbose with your words.

Checking these yourself will make things much easier on the person approving your string. Approving is a very time consuming process that can take 30 seconds or 5 minutes to review, depending on mistakes that were made. If you're making a change to a string, the original was probably not great, so the reviewer has to see why you changed it as well as check for string accuracy -- and this is all with almost no context.