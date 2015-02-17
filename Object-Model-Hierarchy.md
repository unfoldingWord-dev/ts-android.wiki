This page is outdated.
--
Here is a description of the main Object Models used in the app.


####projects.ProjectManager
Maintains a list of source projects within the app and handles loading the Projects, Chapters, and Frames from json provided by the DataStore.

####projects.Project
Encapsulates the source text for a specific translation effort. This source text is subdivided into Chapters and Frames.

> NOTE: Projects in theory may contain multiple languages, however Projects currently only support a single language "en".

####projects.Chapter
Encapsulates a specific set of translation Frames. Chapters mostly act to organize the translation effort into sections for better navigation.

####projects.Frame
Encapsulates a specific piece of translated work. This is the lowest level of translation abstraction (just above the physical text file).

####projects.data.DataStore
Acts as a buffer between the app and the translation sources. This allows objects within the app to easily fetch content from local storage or from a remote server (internet required) without worrying about where it is coming from.

####translations.TranslationManager
Handles all of the translations performed within the app including saving changes and loading saved work. All of this is built on top of the Repo model.

> NOTE: at this point the translation manager only supports a single source project and language. This class will need to be updated to support multiple projects and languages once those become available.

####translations.Repo
Performs git operations including adding, committing, and pushing (other git methods are available though not needed at this time). All translated work is saved within a git repository which may then be pushed to the remote server.