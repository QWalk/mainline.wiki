First go to the [documentation](http://www.qwalk.org/docs) page and click on "Graphical class Hierarchy".  This is an incredibly useful device that lets you see the major players in the code.  Particularly important class types are Method, Wavefunction/Wavefunction\_data, Basis\_function, and Sample\_point/System.  These are the ones that have the most children.


## Developing using Mercurial ##

This is the preferred method of developing.  First, you'll need to install [Mercurial](http://www.selenic.com/mercurial), which is available for Windows, Linux, and Mac

Initialize your QWalk development directory:
  * mkdir qwalk\_devel
  * hg init
  * hg pull https://qwalk.googlecode.com/hg/qwalk
  * hg update
Perform your changes and save them to your local repository
  * hg commit
Keep up-to-date with the mainline by occasionally pulling
  * hg pull
When you're ready to get your code in the mainline:
  * hg pull https://qwalk.googlecode.com/hg/qwalk
  * hg update
  * Make sure that nothing is broken(i.e., compile and test your code)
  * hg bundle changes.hg https://qwalk.googlecode.com/hg/qwalk
  * email the changes.hg to Lucas as an attachment

Integrating patches (reminder to the maintainer)
  * hg unbundle changes.hg
  * hg update

Pushing changes:
  * hg push https://qwalk.googlecode.com/hg/qwalk