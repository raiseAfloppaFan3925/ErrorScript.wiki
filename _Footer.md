---

Footer
````python
from github import wiki
from github import Footer

file = open( 'footer_text.txt' )
footer_text = file.read()

footer = Footer( footer_text )
wiki.footer = footer
````

````ruby
def footer()
    print( 'footer' )
end
````