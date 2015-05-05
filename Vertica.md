http://www.davewentzel.com/taxonomy/term/342

http://www.brainstorm.net.au/install-vertica-7-1-x-with-management-console-on-ubuntu-14-04/

[create swap space on an existing disk]

https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04

[calculating percentages]
> select "SM_C.key", count(*) * 100.0 / sum(count(*)) over() as percent from s1 where "SM_C.key" IS NOT NULL group by "SM_C.key" ORDER BY percent desc; 

[loading data]

http://datadug.com/how-to-use-the-copy-command-to-load-a-file-in-vertica/
