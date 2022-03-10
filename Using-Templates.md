See #194

TO DO

* [ ] Top section needs to be reconciled with bottom section (starting with "Using Templates")
* [ ] Rewrite for Developer vs User perspective



# Using Templates

Templates define four key data:

1. Project-specific options -- e.g. `requireLogin`, `allowLoggedInUserToImport`
2. Node field definitions, including selectable node types and corresponding colors
3. Edge field definitions, including selectable edge types and corresponding colors
4. Header labels to use when exporting and importing



Each project has its own template definition file called `*.template.toml`



The `.toml` template files can be edited manually using any text editor.  But it is generally easier to use the built-in TOML editor.



### `_default.template.toml` vs `template-schema.js`

`template-schema.js` defines the core format of the template toml file.  It lists ALL available parameters, sets some json-editor-specific settings, and has help text.  This is the source of truth for templates.  

* This should not be touched by anyone but developers.



`_default.template.toml` is used as the starting point for any new template file.  If a dataset is requested that does not have a template file, it is cloned from `_default.template.toml`.  So you can use this to define a starting point for projects.  Use this to set stuff like default node and edge types, common feature parameters etc.  The defaults established in the `_default.template.toml` file can differ from those set by `template-schema.js`, and will in fact override those in `template-schema.js`.  

* Administrators might want to modify this to establish a baseline for all projects and then commit it to the repo for all projects.

* Curriculum designers can modify this for their local projects.  They should not commit this to the repo unless the intent is for ALL Net.Create users across all organizations to use these defaults.



---

# New Template Format



As of version 1.4 (March 2022), the new template format now uses TOML, not JSON.  The [TOML](https://toml.io/en/) format is a much more human-friendly file format for settings.

The new template files have an extension of `*.template.toml`.  

TOML files can be edited with any text editor. Visual Studio Code has an extension "Even Better TOML" that will provide syntax highlighting and linting for TOML files.

The old `*.template` JSON templates are no longer necessary, but you probably want to keep them as reference for converting old projects.

The old template format was much in need of a refresh, having gone through many evolutions and expanded its purpose over time.  So in addition to the file format change, we also streamlined some of the configuration fields.  This will require you to do some manual conversion of old template files.



---

# Editing Templates



IMPORTANT: 

* Only administrators can edit templates, e.g. anyone using `http://localhost`, `http://127.0.0.1`, or using `?admin=true`.
* Editing a template modifies the `*.template.toml`files that are saved on the server.
* When a template is being edited, Node and Edge editors are disabled.
* If you're in the middle of editing a Node or Edge, the Template editors will be disabled.



To edit a template:

1. Start Net.Create on the server
2. Log onto Net.Create as an admin
3. Select the "More..." tab
4. Select the "Edit Template" tab

You can edit the current template in a variety of ways.

* Edit Node Type
* Edit Edge Type
* Edit Current Template
* Download Current Template
* New Template
* Import Template File


## Locking Templates

See #200

While editing templates, you cannot edit nodes or edges.  This is because changes to the Template can affect how Nodes and Edges behave and are displayed.  Changes to the template can also result in changes to the dataset (e.g. one node type is remapped to another node type).

Conversely, when you are editing a node or edge, you are not allowed to edit templates.

There is a warning message displayed on the Node/Edge if this occurs.


## "Edit Node Types" / "Edit Edge Types"

Click on the "Edit Node Types" button to edit the node types defined in the current template.
Click on the "Edit Edge Types" button to edit the edge types defined in the current template.

"Edit Node Types" and "Edit Edge Types" allows you to quickly edit just the node type or edge type instead of having to edit the whole current template (that's what "Edit Current Template" does).  The basic functionality is the same as "Edit Current Template".

You can set:

* `label` of the node/edge type -- This is what is displayed in the Node Editor.
* `color` of the node/edge type
* Add new option
* Remove an existing option
* Change the order in which the types appear.

When you are happy with the changes, click "Save".  The template will be updated, the graph redrawn, and the changes written to the current template file on the server.

What happens when you change the `label`?
The `label` field determines what is displayed in the popup menu for Type in the Node Editor or Edge Editor.  If you change an existing `label`:

* The updated `label` will appear in the Node Editor / Edge Editor type menu in place of the old label.
* Any existing node / edge that is using the `label` is not converted.  So if you open any existing node / edge that uses the old `label` in a Node Editor or Edge Editor, it will open with a `blank` type (since the old selection is no longer available for populating the menu).  The node / edge will still the original label information (which you can see if you look at the label in the Node or Edge Table).  You need to manually select and edit the Node and reselect the new label type to change the type.

**New "color" setting for Edge Types**

* Colors for edge types was partially defined and implemented previously.  With the template change, it was easy to add the feature.  So now you can define a different line color for each edge type.  Keep in mind the transparency settings will affect how the edge colors appear.


When editing node types or edge types, if you use the "Change To" field, Net.Create will automatically update your dataset for you: any nodes and edges using the original "Label" type will be updated to use the new "Change To" type.  This change is executed as soon as you click "Save Changes".  Your dataset file on disk will be updated immediately.


### NOTES

* If you inadvertently add a row and leave the "Label" field blank, the system will remove the row when it saves.
* The system automatically adds a "blank default" type option so that Node Types and Edge Types can be set to an un-selected blank state.  This is completely invisible to the user.


## "Edit Current Template"

Clicking "Edit Current Template" will open the current template in the json-editor.  You can then change any value in the template, and hit "Save" to save the changes.

IMPORTANT:

* EXPERTS ONLY!!! Do not edit the whole template if you do not know what you're doing!!! You can inadvertently break the template and dataset with the wrong change.
* The form provides some context and help for each field.

#### Missing Properties: Use "Object Properties"

The json-editor only displays properties that have been defined in the `*.template.toml` file.  In some cases, if for instance you've imported/converted a JSON file or created a new TOML template file from scratch, you may find that you had inadvertently ommitted a property that you would like to change.  These properties will not be available in the editor for modification.

In these cases, you CAN actually add the property by clicking on the "Object Properties" button next to the header section.  For instance, if you find yourself wanting to set the `searchColor` but it was not included in the current template, and is therefore not visible, you would:

1. Edit Current Template
2. Click "Object Properties" next to the main "NetCreate Tempalte" heading
3. Scroll down and check the "searchColor" property
4. The parameter should immediately appear in the editor (you might have to scroll down to see it)

This should only allow you to add properties that have been previously defined in the schema.

## "Download Current Template"

Clicking "Download Current Template" will allow you to download the currently loaded template to a file on your local hard disk via your browser.  The file will have the same name as the template file on the server.

The downloaded file is in TOML format.

You can use this to save backups or as a starting point for defining new templates.


## "New Template"

Clicking "New Template" will replace the currently loaded template with a new blank template cloned from the `_default.template.toml` file in `build/app/assets/templates/_default.template.toml`.  If you save the file it will be saved with the name of the current dataset.  E.g. if you had `tacitus.json` open, and clicked "New Template" then saved the changes, you would now have a `tacitus.template.toml` file.

The main use model here is if you are creating a new dataset, try some changes, and decide you don't like them and want to start fresh with a new template, you can do so without quitting and restarting the app and deleting the old template file.


## "Import Template"

Click "Choose File" and then select a `*.template.toml` file to replace the current template file with a new TOML template file.  

 After you import the template, the editor will be shown.  Review it to make sure it's what you want.  Make any changes.  Then click "Save" to save the template to the server and reload the dataset with the new template.

NOTE: If you don't click "Save", the imported template will not be applied to the current dataset.  You can just click "Cancel" to leave your original template as-is.

This is probably the easiest way to create a new dataset and clone the template from another dataset without restarting the server.


## "Save" / "Cancel" Buttons

All of the template editors will show a "Cancel" and "Save" buttons once you've started editing.

* "Cancel" will exit the node type editing without saving the changes.
* "Save" will save the template changes, apply them to the current dataset, and write the changes to the server.

Saves will overwrite the exisitng `<projectname>.template.toml` file.  The previous version will be saved with a timestamp, so it should be relatively easy to revert if you need to.  But we'll need to keep an eye on accumulating versions and perhaps figure out a solution for this.




---

# SCHEMA

JSON-Editor requires a JSON schema definition in order to properly render the template for editing.  The schema is defined in `build/app/view/netcreate/template-schema.js`.  The schema is intimately tied to the internal data structures, so we do not recommend changing the schema.

Any template data that are loaded rely on the schema for validation and formatting.

This is a description of the schema.

#### General Template Settings

These are general settings that apply to the whole template and are saved at the root level of the data structure.

* `name` -- The name of the template.  This is displayed in the template editor.
* `description` -- A short description of the template.  This is displayed in the template editor.
* `citation`
  * `text` -- Text to display when clicking "Cite Node" or "Cite Edge", e.g. "H213 Prokopios Network"
  * `hidden` -- When true, hides the "Cite Node" and "Cite Edge" buttons.
* `requireLogin` -- Users are required to log in before they can view the graph.
* `hideDeleteNodeButton` -- When true, the "Delete Node" button is removed for admins.  Normally only admins can delete nodes.  This will disallow deleting for everyone if you need to prevent deletions.
* `allowLoggedInUserToImport` -- When true, any logged in user is allowed to import data.  Normally only admins can import data.
* `duplicateWarning` -- Warning message to display if user is trying to create a node that already exists
* `nodeIsLockedMessage` -- Warning message to display if user is trying to edit a node that someone is already editing
* `edgeIsLockedMessage`-- Warning message to display if user is trying to edit a edge that someone is already editing
* `templateIsLockedMessage`-- Warning message to display if user is trying to edit a node or edge while the template is being edited.
* `nodeDefaultTransparency` -- Default transparency for nodes.   You usually want this set to `1.0` otherwise, edges will be displayed behind a translucent node.
* `edgeDefaultTransparency` -- Default transparency for edges.
* `searchColor` -- Outline color of nodes selected via search.
* `sourceColor` -- Outline color of node highlighted during auto complete.

#### Data Fields

The data fields for each node and edge are defined in `nodeDefs` and `edgeDefs`objects.

Each Node Definition and Edge Definition field has required subfields.

* `type` -- Javascript object type, e.g. `string`, `number`, `boolean`, `select`
* `displayLabel` -- Label that is displayed in the Node / Edge Editor and in the Node / Edge table headings.
* `exportLabel`  -- Label to use for exported csv file field names, e.g. you can have a `displayLabel` of `Id`, but export it as `ID`
* `help` -- Help text to display on the Node / Edge Editor form (?) button hover.
* `includeInGraphToolTip` -- nodes only -- When true, this data in this field will be displayed when the user hovers over the node on the graph.
* `hidden` -- When true (checked), this field will not be displayed in the Node / Edge Editor or Node / Edge table. Also hidden fields will **NOT BE EXPORTED.**

The `select` type requires `options`

#### Options

Only for fields with `type = 'select'` you also need to define the options that are availabel.  Each option consists of:

* `label` -- the text label that is displayed in the menu and saved with the node/edge type
* `color`  -- hex color string, e.g. `#FF0000` is red.

#### Built-in Fields

In addition to the custom subfields, there are a number of built-in subfields.  These are in the template primarily so the author can specify the `exportLabel` for these fields.  These fields are created automatically if they are missing.  Their values are automatically set by the system.

* `id`
* `source` -- edge only
* `target` -- edge only
* `created`
* `updated`
* `revision`


## Migrating from JSON to TOML

If you are trying to work with a circa v1.3 data set that uses the old JSON template format, here are a few tips:

##### 1. Use Auto-Conversion 

If you have a matching `<projectname>.template` JSON file, the app will automatically try to load the old template format and convert it to the new TOML format, saving the file as `<projectname>.template.toml`.

* The app expects the `<projectname>.template` file to be in the same folder as the `<projectname>.loki` file, usually in `build/runtime`
* The old `*.template` file will be left on the server so you might want to remove it once you've converted and confirmed that the new template works.
* This isn't VERY well tested, so there may be some older template variants that will fail the conversion.  Please make sure you review the converted file to make sure it makes sense.
* After conversion, you can use the "Edit Current Template" tool to review and modify the template using the built-in json-editor.

##### 2. Manual Migration

You can of course decide to update the template files by hand.  I would recommend starting with the `_default.template.toml` file and copying over changes from the old template rather than starting from scratch.  Here's a summary of the changes in the file format.

* File format changed from `JSON` to `TOML`
* Extension renamed from `*.template` to `*.template.toml`
* General template and app settings have been moved to the top level so that `nodeDefs` (formerly `nodePrompts`) and `edgeDefs` (formerly `edgePrompts`) now only contain field definitions and not other settings:
  * `duplicateWarning` has been moved out of `nodePrompts.label` to the top level
  * `sourceNodeIsLockedmessage` has been renamed `nodeIsLockedMessage` and moved to the top level
  * `edgeIsLockedMessage` has been moved out of `edgePrompts` and moved to the top level
  * node `defaultTransparency` has been renamed `nodeDefaultTransparency` and moved out of `nodePrompts.defaultTransparency` to the top level
  * edge `defaultTransparency` has been renamed `edgeDefaultTransparency` and moved out of `edgePrompts.defaultTransparency` to the top level
  * `citationPrompts` has been renamed `citation`.
  * `citationPrompts.citation` has been renamed `citation.text`
* `nodePrompts` are now `nodeDefs`
* There are a number of new `nodeDef` fields:
  * `id` is now included in the template, mostly to provide a mapping for `exportLabel`, but also for parity across fields.  It is a built-in field and managed by the system.
  * `updated` is another built-in field managed by the system.  The parameters are used for graph tooltips and exportLabels.
  * `created` is another built-in field managed by the system.  The parameters are used for graph tooltips and exportLabels.
* For each regular `nodeDef` field:
  * `type` is now required and defaults to `string`
  * `label` is now `displayLabel` to distinguish it from export label.
  * `exportLabel` is a new field for setting the field name/header for exported csv files.  e.g. use this to name the header `ID` rather than the `Id` displayed in the Node and Edge Tables.
  * `help` is the same
  * `includeInGraphTooltip` defaults to true if not defined
  * `hidden` is the same
* `edgePrompts` are now `edgeDefs`
* There is a new `edgeDef` field:
  * `id` is now included in the template, mostly to provide a mapping for `exportLabel`, but also for parity across fields.  It is a built-in field and managed by the system.
* Each regular `edgeDef` field now also inlcudes (same as `nodeDef` fields):
  * `type` is now required and defaults to `string`
  * `label` is now `displayLabel` to distinguish it from export label.
  * `exportLabel` is a new field for setting the field name/header for exported csv files.  e.g. use this to name the header `ID` rather than the `Id` displayed in the Node and Edge Tables.
  * `help` is the same
  * `hidden` is the same
  * NOTE that `edgeDef` fields do not use the `includeInGraphTooltip` field.
* For both `nodeDef` and `edgeDef` fields set to `type = "select"`(e.g. node type and edge type), the `options` definitions no longer require an `id` field.  This was never really used and removing it simplifies the system.



---

# Template Limitations

As of 3/2022, there are aspects of Template features that are not yet fully implemented.

* Defining New Parameters -- The application only recognizes and can work with a finite set of built-in parameters.  Even though the Template editing makes it feel like you can define new parameters, the application itself only knows how to work with the ones defined in `template-schema.js`  E.g. you can't just define a new field called "Source" and expect it to work.
* 



---

---

---

---

[OLD Writeup as of 3/22 -- Needs review]




# Using Templates

(This duplicates some of the information on https://github.com/netcreateorg/netcreate-2018/wiki/User-Guide -- the "Using Templates" section should be removed from User Guide and linked here)

[This should be rewritten for developers, advanced users, and novice users]

Use the template to set:

* The name of the database to be displayed in the (?) popup
* A short description of the database to be displayed in the (?) popup
* Whether a user needs to login to view the graph.  To hide the graph until the user is logged in, set `requireLogin` to true.  If `requireLogin` is missing or `false` (default), then the graph is always visible.  IMPORTANT: In JSON, `"false"` with quotes evaluates to `true`.  So the entry should be:

```
"requireLogin": true   // NOTE no quotes around 'true'
```

or

```
"requireLogin": false  // NOTE no quotes around 'false'
```


You can define 8 aspects of the node and edge forms:

1. The form field *label*, e.g. "Notes" or "Signifcance"
2. The `type` *options* for both nodes and edges, e.g. "Person", 'Group", etc.
3. The *color* of the node type, e.g. red for "Person"
4. Whether the field should be shown or *hidden* on both the Node Panel and the Node Table and Edge Table views.
5. The *order* of the options fields are defined by the order they appear in the template.
6. The duplicate node warning message "You’re entering a duplicate node.  Do you want to View the Existing node, or Continue creating?"
7. The source node is locked warning message "This node is currently being edited by someone else, please try again later."
8. The edge is locked warning message "This edge is currently being edited by someone else, please try again later."
         

### Default Template

New projects are started using the default template.  You can modify the default template at `build/app/assets/templates/_default.toml.template`.  Be sure to commit any modifications you want to make permanent.

When starting a project, if a template is missing, the system will load the default template.  e.g. if staring `tacitus.json` and there is no `tacitus.template.toml` file, it will load `_default.toml.template`.


### Labels

Set the `label` parameter of the field to define custom labels for the form.  (Note the node field `label` itself has a `label` field).

e.g.

```
    "label": {
                "label":    "Node Title",
                "help":     "A short title for the node",
                "_cmt4":    "/// `Label` is always required and cannot be hidden"
             },
```

### Node/Edge Types

Node type options and Edge type options are defined as an array.  Each type can have as many options as you want.

Node types have an additional `color` parameter that will be used to set the color of the node circle on the graph.

Colors are defined as hex: `#AABBCC`

Note there is a default option with an id of `""` to catch node types that have not been defined.  These will be displayed as light gray.

Options can only be defined for node `type` and edge `type` fields.  They will be ignored on other fields.

e.g.

```
    "type":  {
                "label":    "Type",
                "help":     "Multiple people are a 'Group'",
                "hidden":   false,
                "options": [
                  {
                    "_comment": "Default color when nothing is selected",
                    "id":       "",
                    "label":    "",
                    "color":    "#EEEEEE"
                  },
                  {
                    "id":    "person",
                    "label": "Person",
                    "color": "#66CCFF"
                  },
                  ...
                ]
              }
```

### Hiding Fields

Set the `hidden` parameter of the field to `true` to hide the form element.  The default is `false`.

e.g. this will hide the "info" field:

```
    "info":     {
                  "label": "Approximate Date of Interaction",
                  "help":  "",
                  "hidden": true
                },
```

### "Update"

The "Update" definition in the template does not actually create a new field.  It is a hack that is only used to show or hide the tooltip in the graph.  The actual data is read from `node.meta.updated`, which is automatically generated by the system.

As such, only the following parameters are valid:

* `displayLabel`
* `includeInGraphTooltip`

All other parameters are ignored.


### Tips

* If you edit the template, always check the web console as you load the app to make sure there aren't any errors.  The system should report errors in the template.

* To load an edited template, you need to restart the app.

* **Locked Out** -- If you are inadvertently locked out of editing templates (e.g. someone was in the middle of editing a template when they lost their connection), you can either:
  a). Reload the server (use the terminal to quit and restart NetCreate), or
  b). Use the `ncUnlockAll()` command in the web console to reset the template locking.  You'll need to reload the page after running this.  USE CAUTION when doing this as you may inadvertently interrupt someone legitimately editing the template.