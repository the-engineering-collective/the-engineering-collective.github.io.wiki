## Getting Started

1. Fork the https://github.com/the-engineering-collective/the-engineering-collective.github.io into your own github account.
2. Create/add the content you want
3. Raise a Pull Request to get your changes back into the main repository

## Contributions

There are several ways you can contribute to this collective; 
- Adding new content via Quests
- Updating content as things change and go out of date
- Suggesting new content areas to be added to the collective
- Reviewing and critiquing existing content

If you want to contribute, and please do, if you end up adding any new content, or updating existing content, please run the following command to run some basic spelling checks;

`npm run lint`

The outcome of which will either be; no issues or a set of errors from the markdown-spelling checker. Please address any issues before raising a pull request, as any issues will be found during the build anyway.

**NOTE**: If the spell check raises an error, but the word(s) in question are correct (code be a coding language word etc) then feel free to add the word to the `.spelling` file. This ensures the word won't be picked up as part of future spelling checks.

### New Content

The content of this collective _should_ be community driven. To that end, here's how you can contribute to the material contained inside.

* Decide what content you want to contribute, it can be a whole new 'Quest', update to an existing 'Quest' or maybe a new content area you feel is missing.
* Fork this repository

#### Creating a Quest

   1. Create a new 'Quest' folder beneath `./docs/quests/` - naming conventions: lower case, hyphenated, e.g. `kotlin-engineer`
   2. Add a `index.md` file to the root of this folder (e.g. `kotlin-engineer/index.md`) outlining the Quest, it's Roadmap (see 'Creating a Roadmap' below), the resources, certifications and engineer suggestions (see another Quest README file for an example).

#### Creating a Roadmap

The Roadmap is crucial to each Quest, it helps outline a visual path through the particular _quest_. Roadmaps in this collective have been created via [draw.io](https://www.draw.io/) which is a free diagram creation software, although feel free to use other software as long as the diagrams look similar for consistency. Each roadmap is pretty straight forward, and follows a simple layout: 
  * Each diagram should have a 'key' defining which parts of the roadmap are; Must Know, Good to Know and Further Knowledge. Which _skills_ fit into these categories is up to you as the Quest creator - remember it can always be updated over time!
    * Colour scheme wise, the following colours have been used for the 3 main categories:
      * Yellow - Must Know
      * Light Blue - Good to Know
      * Light Grey - Further Knowledge
  * Each diagram should follow some semblance of order, think of it as a journey from beginner to master - so it makes sense to place the really important 'core' stuff first, then follow with the more complex, 'mastery' level stuff towards the end. 
  * When you're ready to export your diagram from whichever software you've used to create it, it's best to export _only_ the diagram and not any extra page space. This can be done on draw.io via selecting all (Ctrl+A or command+A) and clicking File -> Export as -> PNG... naming conventions wise: <quest>_path.png, e.g. java_path.png
    * When exporting the .png version of the diagram, it's also useful to export the XML version as well, for ease of import if someone wants to update diagram in the future. 
    * Both the exported png and xml files then go into the following project location; docs/assets/img and docs/assets/xml respectively.