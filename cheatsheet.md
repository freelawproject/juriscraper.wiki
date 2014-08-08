You need four or five tools:

1. An IDE such as eclipse/spe/intellij: for writing code
2. lxml-xpath-tester: for testing xpath queries; See http://xpath.courtlistener.com
3. ipython: run and test code (your IDE may do this)
4. http://www.gskinner.com/RegExr/ : test regular expressions
5. mercurial and bitbucket.

Assuming you have mercurial installed, have a bitbucket login and have forked juriscraper on bitbucket, and have locally cloned your fork of juriscraper (do: hg clone https://bitbucket.org/YOURUSERNAME/juriscraper )

An ipython example, assuming you are editing the file "armfor.py":

cd /path/to/your/clone/of/juriscraper/

ipython

import juriscraper

from juriscraper.opinions.united_states.federal_special import armfor

site = armfor.Site(); site.parse()

print site

 (Make some changes to armfor.py in your IDE)

reload(armfor); site = armfor.Site(); site.parse();

print site

 (continue the last three steps until it works)

 But always test with: 

cd /usr/local/juriscraper (or whatever the path to your juriscraper is)

python sample_caller.py -c opinions.united_states.federal.armfor -b -vv

and

python tests/tests.py

hg add [path_to_your_file/file.py]

hg status -do things look sane?

hg commit -type a summary msg


 or if you just have one thing to commit:

hg commit -m "commit message" filename

hg push -use your bitbucket login

go to bitbucket and issue pull request.

Common mistake: if you create a new scraper, be sure to add its filename to the __init__.py file in its directory.