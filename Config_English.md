`{

  "type": "block",

  "contains": []

}`

type means the type of action.

"block" means don't redirect contains.

"allow" means only redirect contains.



"contains"is a array of String.It means the gather of classes whose path contain the strings.

e.g.

`{

  "type": "allow",

  "contains": [

    "net.minecraft"

  ]

}`

only minecraft

`{

  "type": "block",

  "contains": [

    "com.Hileb"

  ]

}`

no hileb mods...

the name may appears at crash_report.