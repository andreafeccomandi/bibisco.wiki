#### 1) Are projects created with bibisco version 1 compatible with projects created with version 2?

No. Starting from version 2.0, bibisco is based on a completely different technology (node.js) compared to version 1.0 (java), so the projects created with version 1 of bibisco are not compatible with version 2. Then, if you are at the final chapters of your book on bibisco version 1, I suggest to finish it, and go to version 2 for a new project!

#### 2) Are projects created with bibisco Community Edition compatible with projects created with bibisco Supporters Edition?

Yes. They are fully compatible.

#### 3) What are the differences between bibisco Community Edition and bibisco Supporters Edition?

The complete list of differences can be found on the [bibisco website](www.bibisco.com).

#### 4) How can I set dark mode?

Take a look at [this video](https://youtu.be/sqdFWhhBy2M).

#### 5) When I attempt to run bibisco on Windows, it does not start due to missing node.dll error.

"node.dll missing error" is a known problem related to windows operating systems and not to bibisco.

On the web there are many articles (just googling "node.dll missing error") that suggest how to try to solve the problem.

As you can understand, I can not take responsibility for suggesting one in particular.

bibisco's users are sharing the solutions found here [here](https://github.com/andreafeccomandi/bibisco/issues/171).

#### 6) When I run bibisco on Mac, bibisco crashes and report a read-only filesystem error.

![Error on Mac](https://github.com/andreafeccomandi/bibisco/blob/master/images/mac_readonly_filesystem_error.png)

This usually happens if you don't move bibisco.app to Application directory and you launch it from virtual volume (dmg file).

![Run bibisco inside dmg](https://github.com/andreafeccomandi/bibisco/blob/master/images/mac_launch_inside_dmg_archive.jpg)

To solve this you have to simply move the bibisco.app to Application directory using bibisco installer or the Finder (NOT the terminal).

This is due to App Translocation and these links should help you to better understand:

https://lapcatsoftware.com/articles/app-translocation.html

http://krypted.com/mac-security/app-translocation-services-os-x-10-12/

