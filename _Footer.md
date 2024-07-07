````python
from github import wiki
from github import Footer

file = open( 'footer_text.txt' )
footer_text = file.read()

footer = Footer( footer_text )
wiki.footer = footer
````

````json
{
    "node_type" : "Program",
    "body" : [
    {
        "node_type" : "Comment",
        "content" : "🐈"
    }
    ]
}
````