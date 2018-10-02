# Using Templates

The template system can now define five aspects of the node and edge forms:

1. The form field *label*, e.g. "Notes" or "Signifcance"
2. The `type` *options* for both nodes and edges, e.g. "Person", 'Group", etc.
3. The *color* of the node type, e.g. red for "Person"
4. Whether the field should be shown or *hidden* on both the Node Panel and the Node Table and Edge Table views.
5. The *order* of the options fields are defined by the order they appear in the template.

## Labels

Set the `label` parameter of the field to define custom labels for the form.  (Note the node field `label` itself has a `label` field).

e.g.
```
    "label": {
                "label":    "Node Title",
                "help":     "A short title for the node",
                "_cmt4":    "/// `Label` is always required and cannot be hidden"
             },
```

## Node/Edge Types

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

## Hiding Fields

Set the `hidden` parameter of the field to `true` to hide the form element.  The default is `false`.

e.g. this will hide the "info" field:
```
    "info":     {
                  "label": "Approximate Date of Interaction",
                  "help":  "",
                  "hidden": true
                },
```


## Tips

If you edit the template, always check the web console as you load the app to make sure there aren't any errors.  The system should report errors in the template.