# migrate.plx

* load lists
  * recursive routine
    * get all rl1_units with parent id '0'
    * loop through rl1_unit results
      * if rl1_parent = '0', add new top level rl2_list;
        * add rl2_list id to rl1_unit => rl2_list lookup table;
      * if rl1_parent != '0', use lookup table to find rl2_list parent id;
        * add new rl2_list under parent
        * add rl2_list id to rl1_unit => rl2_list lookup table;
      * lookup all lists in rl1 under rl1_unit
        * loop through rl1_lists in rl1_unit
          * add rl2_list to rl2_'unit'
          * add to lookup table

* load users
