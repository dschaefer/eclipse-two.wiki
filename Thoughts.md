Eclipse Two is an IDE built on top of Electron. This page is a haphazard collection of thoughts about how we could do that.

Electron has the main process which then starts up renderer processes in Browser Windows. Haven't given too much thought about what belongs in the main process. Everything so far is in the renderer. Once we start to deal with multiple Windows being open and making sure the contents are consistent between them. Assuming we want that. I notice that VSCode doesn't support multiple windows on the same workspace.

Extensions are specified as a directory that contains a package.json file with fields for specifying the module to load for core (main process) and ui (renderer processes) content. An interface is provided that must be exported by a class in the module.

The current UI layout involves a Nav bar at the top that allows the user to select pages. Extensions provide the pages. Users can customize the pages that are shown in the bar and the order. The Nav bar has an edit mode that allows the tabs to be moved around and closed. A menu is provided to add new ones.

Product UI customization down with a json config file that lists the initial pages to show, in order. The user can reset to this initial order with the Nav bar menu.