### How to edit the Query menu

The Query menu is written in an erb file.

Inside the `source/layouts/layout.erb` the code 

`<%= ERB.new(File.read("source/layouts/crud/query.erb")).result(binding) %>` renders the Query menu.

In order to modify the Query menu, open the  `source/layouts/crud/query.erb` file, which is basically simple html.
