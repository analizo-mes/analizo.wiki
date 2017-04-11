```
when is experimental at t/features/step_definitions/analizo_steps.pl line 112.
when is experimental at t/features/step_definitions/analizo_steps.pl line 115.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
sysread() is deprecated on :utf8 handles at /usr/share/perl5/File/Slurp.pm line 225.
#   Failed test '         Then analizo must report that "main" depends on "hello_world"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/language_support.feature line 9.
# ok 1 - Starting to execute step: analizo must report that "main" depends on "hello_world"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 88.
# #                   'digraph callgraph
# # {
# # 
# #   /* list of nodes */
# #   "hello__world_8c";
# #   "hello__world_8h";
# #   "main_8c";
# # 
# #   /* list of edges */
# #   "hello__world_8c" -> "hello__world_8h" [label = "3",style = "solid"];
# #   "main_8c" -> "hello__world_8c" [label = "3",style = "solid"];
# # }
# # '
# #     doesn't match '(?^u:"main" -> "hello_world")'
# 1..2
#   Failed test '         Then analizo must report that "main::main()" depends on "hello_world::hello_world_say(hello_world *)"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/language_support.feature line 19.
# ok 1 - Starting to execute step: analizo must report that "main::main()" depends on "hello_world::hello_world_say(hello_world *)"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 88.
# #                   'digraph callgraph
# # {
# # 
# #   /* list of nodes */
# #   "hello__world_8c::hello_world_destroy(hello_world *)" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_id" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_new()" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_say(hello_world *)" [group="hello__world_8c"];
# #   "hello__world_8h::_hello_world::id" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_destroy(hello_world *)" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_new()" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_say(hello_world *)" [group="hello__world_8h"];
# #   "main_8c::main()" [group="main_8c"];
# # 
# #   /* list of edges */
# #   "hello__world_8c::hello_world_destroy(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8c::hello_world_new()" -> "hello__world_8c::hello_world_id" [style = "dashed"];
# #   "hello__world_8c::hello_world_new()" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8c::hello_world_say(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_destroy(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_new()" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_say(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_destroy(hello_world *)" [style = "solid"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_new()" [style = "solid"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_say(hello_world *)" [style = "solid"];
# # }
# # '
# #     doesn't match '(?^u:"main\:\:main\(\)" -> "hello_world\:\:hello_world_say\(hello_world\ \*\)")'
# 1..2
#   Failed test '         Then analizo must report that "hello_world::hello_world_say(hello_world *)" depends on "hello_world::_hello_world::id"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/language_support.feature line 30.
# ok 1 - Starting to execute step: analizo must report that "hello_world::hello_world_say(hello_world *)" depends on "hello_world::_hello_world::id"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 88.
# #                   'digraph callgraph
# # {
# # 
# #   /* list of nodes */
# #   "hello__world_8c::hello_world_destroy(hello_world *)" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_id" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_new()" [group="hello__world_8c"];
# #   "hello__world_8c::hello_world_say(hello_world *)" [group="hello__world_8c"];
# #   "hello__world_8h::_hello_world::id" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_destroy(hello_world *)" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_new()" [group="hello__world_8h"];
# #   "hello__world_8h::hello_world_say(hello_world *)" [group="hello__world_8h"];
# #   "main_8c::main()" [group="main_8c"];
# # 
# #   /* list of edges */
# #   "hello__world_8c::hello_world_destroy(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8c::hello_world_new()" -> "hello__world_8c::hello_world_id" [style = "dashed"];
# #   "hello__world_8c::hello_world_new()" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8c::hello_world_say(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_destroy(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_new()" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "hello__world_8h::hello_world_say(hello_world *)" -> "hello__world_8h::_hello_world::id" [style = "dashed"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_destroy(hello_world *)" [style = "solid"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_new()" [style = "solid"];
# #   "main_8c::main()" -> "hello__world_8c::hello_world_say(hello_world *)" [style = "solid"];
# # }
# # '
# #     doesn't match '(?^u:"hello_world\:\:hello_world_say\(hello_world\ \*\)" -> "hello_world\:\:_hello_world\:\:id")'
# 1..2
#   Failed test '         Then analizo must report that the project has total_modules = 2'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/language_support.feature line 41.
# ok 1 - Starting to execute step: analizo must report that the project has total_modules = 2
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 104.
# #          got: 3
# #     expected: 2
# 1..2
#   Failed test '         Then the output must match "_module: native_backend"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/language_support.feature line 88.
# ok 1 - Starting to execute step: the output must match "_module: native_backend"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 26.
# #                   '---
# # acc_kurtosis: 0
# # acc_mean: 0.333333333333333
# # acc_mode: 0
# # acc_quantile_lower: 0
# # acc_quantile_max: 1
# # acc_quantile_median: 0
# # acc_quantile_min: 0
# # acc_quantile_ninety_five: 1
# # acc_quantile_upper: 0.5
# # acc_skewness: 0
# # acc_standard_deviation: 0.577350269189626
# # acc_sum: 1
# # acc_variance: 0.333333333333333
# # accm_kurtosis: 0
# # accm_mean: 1
# # accm_mode: 1
# # accm_quantile_lower: 1
# # accm_quantile_max: 1
# # accm_quantile_median: 1
# # accm_quantile_min: 1
# # accm_quantile_ninety_five: 1
# # accm_quantile_upper: 1
# # accm_skewness: 0
# # accm_standard_deviation: 0
# # accm_sum: 3
# # accm_variance: 0
# # amloc_kurtosis: 0
# # amloc_mean: 3
# # amloc_mode: 3
# # amloc_quantile_lower: 3
# # amloc_quantile_max: 3
# # amloc_quantile_median: 3
# # amloc_quantile_min: 3
# # amloc_quantile_ninety_five: 3
# # amloc_quantile_upper: 3
# # amloc_skewness: 0
# # amloc_standard_deviation: 0
# # amloc_sum: 9
# # amloc_variance: 0
# # an_kurtosis: 0
# # an_mean: 0
# # an_mode: 0
# # an_quantile_lower: 0
# # an_quantile_max: 0
# # an_quantile_median: 0
# # an_quantile_min: 0
# # an_quantile_ninety_five: 0
# # an_quantile_upper: 0
# # an_skewness: 0
# # an_standard_deviation: 0
# # an_sum: 0
# # an_variance: 0
# # anpm_kurtosis: 0
# # anpm_mean: 0.5
# # anpm_mode: ~
# # anpm_quantile_lower: 0.25
# # anpm_quantile_max: 1
# # anpm_quantile_median: 0.5
# # anpm_quantile_min: 0
# # anpm_quantile_ninety_five: 1
# # anpm_quantile_upper: 0.75
# # anpm_skewness: 0
# # anpm_standard_deviation: 0.5
# # anpm_sum: 1.5
# # anpm_variance: 0.25
# # asom_kurtosis: 0
# # asom_mean: 0
# # asom_mode: 0
# # asom_quantile_lower: 0
# # asom_quantile_max: 0
# # asom_quantile_median: 0
# # asom_quantile_min: 0
# # asom_quantile_ninety_five: 0
# # asom_quantile_upper: 0
# # asom_skewness: 0
# # asom_standard_deviation: 0
# # asom_sum: 0
# # asom_variance: 0
# # auv_kurtosis: 0
# # auv_mean: 0
# # auv_mode: 0
# # auv_quantile_lower: 0
# # auv_quantile_max: 0
# # auv_quantile_median: 0
# # auv_quantile_min: 0
# # auv_quantile_ninety_five: 0
# # auv_quantile_upper: 0
# # auv_skewness: 0
# # auv_standard_deviation: 0
# # auv_sum: 0
# # auv_variance: 0
# # bd_kurtosis: 0
# # bd_mean: 0
# # bd_mode: 0
# # bd_quantile_lower: 0
# # bd_quantile_max: 0
# # bd_quantile_median: 0
# # bd_quantile_min: 0
# # bd_quantile_ninety_five: 0
# # bd_quantile_upper: 0
# # bd_skewness: 0
# # bd_standard_deviation: 0
# # bd_sum: 0
# # bd_variance: 0
# # bf_kurtosis: 0
# # bf_mean: 0
# # bf_mode: 0
# # bf_quantile_lower: 0
# # bf_quantile_max: 0
# # bf_quantile_median: 0
# # bf_quantile_min: 0
# # bf_quantile_ninety_five: 0
# # bf_quantile_upper: 0
# # bf_skewness: 0
# # bf_standard_deviation: 0
# # bf_sum: 0
# # bf_variance: 0
# # cbo_kurtosis: 0
# # cbo_mean: 0.333333333333333
# # cbo_mode: 0
# # cbo_quantile_lower: 0
# # cbo_quantile_max: 1
# # cbo_quantile_median: 0
# # cbo_quantile_min: 0
# # cbo_quantile_ninety_five: 1
# # cbo_quantile_upper: 0.5
# # cbo_skewness: 0
# # cbo_standard_deviation: 0.577350269189626
# # cbo_sum: 1
# # cbo_variance: 0.333333333333333
# # change_cost: 0.44
# # da_kurtosis: 0
# # da_mean: 0
# # da_mode: 0
# # da_quantile_lower: 0
# # da_quantile_max: 0
# # da_quantile_median: 0
# # da_quantile_min: 0
# # da_quantile_ninety_five: 0
# # da_quantile_upper: 0
# # da_skewness: 0
# # da_standard_deviation: 0
# # da_sum: 0
# # da_variance: 0
# # dbz_kurtosis: 0
# # dbz_mean: 0
# # dbz_mode: 0
# # dbz_quantile_lower: 0
# # dbz_quantile_max: 0
# # dbz_quantile_median: 0
# # dbz_quantile_min: 0
# # dbz_quantile_ninety_five: 0
# # dbz_quantile_upper: 0
# # dbz_skewness: 0
# # dbz_standard_deviation: 0
# # dbz_sum: 0
# # dbz_variance: 0
# # df_kurtosis: 0
# # df_mean: 0
# # df_mode: 0
# # df_quantile_lower: 0
# # df_quantile_max: 0
# # df_quantile_median: 0
# # df_quantile_min: 0
# # df_quantile_ninety_five: 0
# # df_quantile_upper: 0
# # df_skewness: 0
# # df_standard_deviation: 0
# # df_sum: 0
# # df_variance: 0
# # dit_kurtosis: 0
# # dit_mean: 0
# # dit_mode: 0
# # dit_quantile_lower: 0
# # dit_quantile_max: 0
# # dit_quantile_median: 0
# # dit_quantile_min: 0
# # dit_quantile_ninety_five: 0
# # dit_quantile_upper: 0
# # dit_skewness: 0
# # dit_standard_deviation: 0
# # dit_sum: 0
# # dit_variance: 0
# # dnp_kurtosis: 0
# # dnp_mean: 0
# # dnp_mode: 0
# # dnp_quantile_lower: 0
# # dnp_quantile_max: 0
# # dnp_quantile_median: 0
# # dnp_quantile_min: 0
# # dnp_quantile_ninety_five: 0
# # dnp_quantile_upper: 0
# # dnp_skewness: 0
# # dnp_standard_deviation: 0
# # dnp_sum: 0
# # dnp_variance: 0
# # dupv_kurtosis: 0
# # dupv_mean: 0
# # dupv_mode: 0
# # dupv_quantile_lower: 0
# # dupv_quantile_max: 0
# # dupv_quantile_median: 0
# # dupv_quantile_min: 0
# # dupv_quantile_ninety_five: 0
# # dupv_quantile_upper: 0
# # dupv_skewness: 0
# # dupv_standard_deviation: 0
# # dupv_sum: 0
# # dupv_variance: 0
# # fgbo_kurtosis: 0
# # fgbo_mean: 0
# # fgbo_mode: 0
# # fgbo_quantile_lower: 0
# # fgbo_quantile_max: 0
# # fgbo_quantile_median: 0
# # fgbo_quantile_min: 0
# # fgbo_quantile_ninety_five: 0
# # fgbo_quantile_upper: 0
# # fgbo_skewness: 0
# # fgbo_standard_deviation: 0
# # fgbo_sum: 0
# # fgbo_variance: 0
# # lcom4_kurtosis: 0
# # lcom4_mean: 1.33333333333333
# # lcom4_mode: 1
# # lcom4_quantile_lower: 1
# # lcom4_quantile_max: 2
# # lcom4_quantile_median: 1
# # lcom4_quantile_min: 1
# # lcom4_quantile_ninety_five: 2
# # lcom4_quantile_upper: 1.5
# # lcom4_skewness: 0
# # lcom4_standard_deviation: 0.577350269189626
# # lcom4_sum: 4
# # lcom4_variance: 0.333333333333333
# # loc_kurtosis: 0
# # loc_mean: 4
# # loc_mode: 3
# # loc_quantile_lower: 3
# # loc_quantile_max: 6
# # loc_quantile_median: 3
# # loc_quantile_min: 3
# # loc_quantile_ninety_five: 6
# # loc_quantile_upper: 4.5
# # loc_skewness: 0
# # loc_standard_deviation: 1.73205080756888
# # loc_sum: 12
# # loc_variance: 3
# # mlk_kurtosis: 0
# # mlk_mean: 0
# # mlk_mode: 0
# # mlk_quantile_lower: 0
# # mlk_quantile_max: 0
# # mlk_quantile_median: 0
# # mlk_quantile_min: 0
# # mlk_quantile_ninety_five: 0
# # mlk_quantile_upper: 0
# # mlk_skewness: 0
# # mlk_standard_deviation: 0
# # mlk_sum: 0
# # mlk_variance: 0
# # mmloc_kurtosis: 0
# # mmloc_mean: 3
# # mmloc_mode: 3
# # mmloc_quantile_lower: 3
# # mmloc_quantile_max: 3
# # mmloc_quantile_median: 3
# # mmloc_quantile_min: 3
# # mmloc_quantile_ninety_five: 3
# # mmloc_quantile_upper: 3
# # mmloc_skewness: 0
# # mmloc_standard_deviation: 0
# # mmloc_sum: 9
# # mmloc_variance: 0
# # noa_kurtosis: 0
# # noa_mean: 0.333333333333333
# # noa_mode: 0
# # noa_quantile_lower: 0
# # noa_quantile_max: 1
# # noa_quantile_median: 0
# # noa_quantile_min: 0
# # noa_quantile_ninety_five: 1
# # noa_quantile_upper: 0.5
# # noa_skewness: 0
# # noa_standard_deviation: 0.577350269189626
# # noa_sum: 1
# # noa_variance: 0.333333333333333
# # noc_kurtosis: 0
# # noc_mean: 0
# # noc_mode: 0
# # noc_quantile_lower: 0
# # noc_quantile_max: 0
# # noc_quantile_median: 0
# # noc_quantile_min: 0
# # noc_quantile_ninety_five: 0
# # noc_quantile_upper: 0
# # noc_skewness: 0
# # noc_standard_deviation: 0
# # noc_sum: 0
# # noc_variance: 0
# # nom_kurtosis: 0
# # nom_mean: 1.33333333333333
# # nom_mode: 1
# # nom_quantile_lower: 1
# # nom_quantile_max: 2
# # nom_quantile_median: 1
# # nom_quantile_min: 1
# # nom_quantile_ninety_five: 2
# # nom_quantile_upper: 1.5
# # nom_skewness: 0
# # nom_standard_deviation: 0.577350269189626
# # nom_sum: 4
# # nom_variance: 0.333333333333333
# # npa_kurtosis: 0
# # npa_mean: 0
# # npa_mode: 0
# # npa_quantile_lower: 0
# # npa_quantile_max: 0
# # npa_quantile_median: 0
# # npa_quantile_min: 0
# # npa_quantile_ninety_five: 0
# # npa_quantile_upper: 0
# # npa_skewness: 0
# # npa_standard_deviation: 0
# # npa_sum: 0
# # npa_variance: 0
# # npm_kurtosis: 0
# # npm_mean: 1.33333333333333
# # npm_mode: 1
# # npm_quantile_lower: 1
# # npm_quantile_max: 2
# # npm_quantile_median: 1
# # npm_quantile_min: 1
# # npm_quantile_ninety_five: 2
# # npm_quantile_upper: 1.5
# # npm_skewness: 0
# # npm_standard_deviation: 0.577350269189626
# # npm_sum: 4
# # npm_variance: 0.333333333333333
# # obaa_kurtosis: 0
# # obaa_mean: 0
# # obaa_mode: 0
# # obaa_quantile_lower: 0
# # obaa_quantile_max: 0
# # obaa_quantile_median: 0
# # obaa_quantile_min: 0
# # obaa_quantile_ninety_five: 0
# # obaa_quantile_upper: 0
# # obaa_skewness: 0
# # obaa_standard_deviation: 0
# # obaa_sum: 0
# # obaa_variance: 0
# # osf_kurtosis: 0
# # osf_mean: 0
# # osf_mode: 0
# # osf_quantile_lower: 0
# # osf_quantile_max: 0
# # osf_quantile_median: 0
# # osf_quantile_min: 0
# # osf_quantile_ninety_five: 0
# # osf_quantile_upper: 0
# # osf_skewness: 0
# # osf_standard_deviation: 0
# # osf_sum: 0
# # osf_variance: 0
# # pitfc_kurtosis: 0
# # pitfc_mean: 0
# # pitfc_mode: 0
# # pitfc_quantile_lower: 0
# # pitfc_quantile_max: 0
# # pitfc_quantile_median: 0
# # pitfc_quantile_min: 0
# # pitfc_quantile_ninety_five: 0
# # pitfc_quantile_upper: 0
# # pitfc_skewness: 0
# # pitfc_standard_deviation: 0
# # pitfc_sum: 0
# # pitfc_variance: 0
# # rfc_kurtosis: 0
# # rfc_mean: 1.66666666666667
# # rfc_mode: 1
# # rfc_quantile_lower: 1
# # rfc_quantile_max: 3
# # rfc_quantile_median: 1
# # rfc_quantile_min: 1
# # rfc_quantile_ninety_five: 3
# # rfc_quantile_upper: 2
# # rfc_skewness: 0
# # rfc_standard_deviation: 1.15470053837925
# # rfc_sum: 5
# # rfc_variance: 1.33333333333333
# # rogu_kurtosis: 0
# # rogu_mean: 0
# # rogu_mode: 0
# # rogu_quantile_lower: 0
# # rogu_quantile_max: 0
# # rogu_quantile_median: 0
# # rogu_quantile_min: 0
# # rogu_quantile_ninety_five: 0
# # rogu_quantile_upper: 0
# # rogu_skewness: 0
# # rogu_standard_deviation: 0
# # rogu_sum: 0
# # rogu_variance: 0
# # rsva_kurtosis: 0
# # rsva_mean: 0
# # rsva_mode: 0
# # rsva_quantile_lower: 0
# # rsva_quantile_max: 0
# # rsva_quantile_median: 0
# # rsva_quantile_min: 0
# # rsva_quantile_ninety_five: 0
# # rsva_quantile_upper: 0
# # rsva_skewness: 0
# # rsva_standard_deviation: 0
# # rsva_sum: 0
# # rsva_variance: 0
# # saigv_kurtosis: 0
# # saigv_mean: 0
# # saigv_mode: 0
# # saigv_quantile_lower: 0
# # saigv_quantile_max: 0
# # saigv_quantile_median: 0
# # saigv_quantile_min: 0
# # saigv_quantile_ninety_five: 0
# # saigv_quantile_upper: 0
# # saigv_skewness: 0
# # saigv_standard_deviation: 0
# # saigv_sum: 0
# # saigv_variance: 0
# # sc_kurtosis: 0
# # sc_mean: 0.666666666666667
# # sc_mode: 0
# # sc_quantile_lower: 0
# # sc_quantile_max: 2
# # sc_quantile_median: 0
# # sc_quantile_min: 0
# # sc_quantile_ninety_five: 2
# # sc_quantile_upper: 1
# # sc_skewness: 0
# # sc_standard_deviation: 1.15470053837925
# # sc_sum: 2
# # sc_variance: 1.33333333333333
# # total_abstract_classes: 0
# # total_cof: 0.166666666666667
# # total_eloc: 16
# # total_loc: 12
# # total_methods_per_abstract_class: 0
# # total_modules: 3
# # total_modules_with_defined_attributes: 1
# # total_modules_with_defined_methods: 3
# # total_nom: 4
# # ua_kurtosis: 0
# # ua_mean: 0
# # ua_mode: 0
# # ua_quantile_lower: 0
# # ua_quantile_max: 0
# # ua_quantile_median: 0
# # ua_quantile_min: 0
# # ua_quantile_ninety_five: 0
# # ua_quantile_upper: 0
# # ua_skewness: 0
# # ua_standard_deviation: 0
# # ua_sum: 0
# # ua_variance: 0
# # uaf_kurtosis: 0
# # uaf_mean: 0
# # uaf_mode: 0
# # uaf_quantile_lower: 0
# # uaf_quantile_max: 0
# # uaf_quantile_median: 0
# # uaf_quantile_min: 0
# # uaf_quantile_ninety_five: 0
# # uaf_quantile_upper: 0
# # uaf_skewness: 0
# # uaf_standard_deviation: 0
# # uaf_sum: 0
# # uaf_variance: 0
# # uav_kurtosis: 0
# # uav_mean: 0
# # uav_mode: 0
# # uav_quantile_lower: 0
# # uav_quantile_max: 0
# # uav_quantile_median: 0
# # uav_quantile_min: 0
# # uav_quantile_ninety_five: 0
# # uav_quantile_upper: 0
# # uav_skewness: 0
# # uav_standard_deviation: 0
# # uav_sum: 0
# # uav_variance: 0
# # ---
# # _filename:
# #   - Backend.java
# # _module: Backend
# # acc: 1
# # accm: 1
# # amloc: 3
# # an: 0
# # anpm: 1
# # asom: 0
# # auv: 0
# # bd: 0
# # bf: 0
# # cbo: 0
# # da: 0
# # dbz: 0
# # df: 0
# # dit: 0
# # dnp: 0
# # dupv: 0
# # fgbo: 0
# # lcom4: 1
# # loc: 3
# # mlk: 0
# # mmloc: 3
# # noa: 0
# # noc: 0
# # nom: 1
# # npa: 0
# # npm: 1
# # obaa: 0
# # osf: 0
# # pitfc: 0
# # rfc: 1
# # rogu: 0
# # rsva: 0
# # saigv: 0
# # sc: 0
# # ua: 0
# # uaf: 0
# # uav: 0
# # ---
# # _filename:
# #   - native_backend.c
# # _module: native__backend_8c
# # acc: 0
# # accm: 1
# # amloc: 3
# # an: 0
# # anpm: 0
# # asom: 0
# # auv: 0
# # bd: 0
# # bf: 0
# # cbo: 0
# # da: 0
# # dbz: 0
# # df: 0
# # dit: 0
# # dnp: 0
# # dupv: 0
# # fgbo: 0
# # lcom4: 1
# # loc: 3
# # mlk: 0
# # mmloc: 3
# # noa: 0
# # noc: 0
# # nom: 1
# # npa: 0
# # npm: 1
# # obaa: 0
# # osf: 0
# # pitfc: 0
# # rfc: 1
# # rogu: 0
# # rsva: 0
# # saigv: 0
# # sc: 0
# # ua: 0
# # uaf: 0
# # uav: 0
# # ---
# # _filename:
# #   - UI.java
# # _module: UI
# # acc: 0
# # accm: 1
# # amloc: 3
# # an: 0
# # anpm: 0.5
# # asom: 0
# # auv: 0
# # bd: 0
# # bf: 0
# # cbo: 1
# # da: 0
# # dbz: 0
# # df: 0
# # dit: 0
# # dnp: 0
# # dupv: 0
# # fgbo: 0
# # lcom4: 2
# # loc: 6
# # mlk: 0
# # mmloc: 3
# # noa: 1
# # noc: 0
# # nom: 2
# # npa: 0
# # npm: 2
# # obaa: 0
# # osf: 0
# # pitfc: 0
# # rfc: 3
# # rogu: 0
# # rsva: 0
# # saigv: 0
# # sc: 2
# # ua: 0
# # uaf: 0
# # uav: 0
# # '
# #     doesn't match '(?^u:_module: native_backend|_module\:\ native_backend)'
# 1..2
#   Failed test '         Then analizo must report that module hello_world has _filename = [hello_world.c,hello_world.h]'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/module_file_mapping.feature line 24.
# ok 1 - Starting to execute step: analizo must report that module hello_world has _filename = [hello_world.c,hello_world.h]
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 117.
# #     Structures begin differing at:
# #          $got = undef
# #     $expected = ARRAY(0x557defe43220)
# 1..2
#   Failed test '         Then the output must not match "---"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/metrics-batch.feature line 30.
# ok 1 - Starting to execute step: the output must not match "---"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 30.
# #                   '--- sequential-sorted.csv	2017-04-11 17:30:35.748721889 -0300
# # +++ parallel-sorted.csv	2017-04-11 17:30:35.752721889 -0300
# # @@ -1,4 +1,4 @@
# # -c,0,1.33333333333333,,0.5,3,1,0,3,2,0,1.52752523165195,4,2.33333333333333,0,1,1,1,1,1,1,1,1,0,0,3,0,0,6.33333333333333,4,4,11,4,4,11,7.5,0,4.04145188432738,19,16.3333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.444444444444444,0.666666666666667,0.333333333333333,0.666666666666667,0.666666666666667,0,0.666666666666667,0.666666666666667,0,0.384900179459751,1.33333333333333,0.148148148148148,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0.75,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1.66666666666667,1,1,3,1,1,3,2,0,1.15470053837925,5,1.33333333333333,0,11.6666666666667,12,11.5,12,12,11,12,12,0,0.577350269189659,35,0.333333333333371,0,0,0,0,0,0,0,0,0,0,0,0,0,0,7,5,5,11,5,5,11,8,0,3.46410161513775,21,12,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2.33333333333333,3,2,3,3,1,3,3,0,1.15470053837925,7,1.33333333333333,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0,2.33333333333333,3,2,3,3,1,3,3,0,1.15470053837925,7,1.33333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,5.66666666666667,,5,7,6,4,7,6.5,0,1.52752523165195,17,2.33333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1.33333333333333,,0.5,3,1,0,3,2,0,1.52752523165195,4,2.33333333333333,0,0.666666666666667,35,35,0,3,2,3,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
# # +c,0,1.33333333333333,,0.5,3,1,0,3,2,0,1.52752523165195,4,2.33333333333333,0,1,1,1,1,1,1,1,1,0,0,3,0,0,6.33333333333333,4,4,11,4,4,11,7.5,0,4.04145188432738,19,16.3333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.444444444444445,0.666666666666667,0.333333333333333,0.666666666666667,0.666666666666667,0,0.666666666666667,0.666666666666667,0,0.384900179459751,1.33333333333333,0.148148148148148,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0.75,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1.66666666666667,1,1,3,1,1,3,2,0,1.15470053837925,5,1.33333333333333,0,11.6666666666667,12,11.5,12,12,11,12,12,0,0.577350269189659,35,0.333333333333371,0,0,0,0,0,0,0,0,0,0,0,0,0,0,7,5,5,11,5,5,11,8,0,3.46410161513775,21,12,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2.33333333333333,3,2,3,3,1,3,3,0,1.15470053837925,7,1.33333333333333,0,0.666666666666667,1,0.5,1,1,0,1,1,0,0.577350269189626,2,0.333333333333333,0,2.33333333333333,3,2,3,3,1,3,3,0,1.15470053837925,7,1.33333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,5.66666666666667,,5,7,6,4,7,6.5,0,1.52752523165195,17,2.33333333333333,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1.33333333333333,,0.5,3,1,0,3,2,0,1.52752523165195,4,2.33333333333333,0,0.666666666666667,35,35,0,3,2,3,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
# #  cpp,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,1,1,1,1,1,1,1,1,0,0,2,0,0,8.5,,5.75,14,8.5,3,14,11.25,0,7.77817459305202,17,60.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0.75,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1.5,,1.25,2,1.5,1,2,1.75,0,0.707106781186548,3,0.5,0,13,,12.5,14,13,12,14,13.5,0,1.4142135623731,26,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,8.5,,5.75,14,8.5,3,14,11.25,0,7.77817459305202,17,60.5,0,1.5,,0.75,3,1.5,0,3,2.25,0,2.12132034355964,3,4.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2.5,,1.75,4,2.5,1,4,3.25,0,2.12132034355964,5,4.5,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,2,,1.5,3,2,1,3,2.5,0,1.4142135623731,4,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,5.5,,4.25,8,5.5,3,8,6.75,0,3.53553390593274,11,12.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,0.5,40,26,0,2,1,2,5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
# #  id,acc_kurtosis,acc_mean,acc_mode,acc_quantile_lower,acc_quantile_max,acc_quantile_median,acc_quantile_min,acc_quantile_ninety_five,acc_quantile_upper,acc_skewness,acc_standard_deviation,acc_sum,acc_variance,accm_kurtosis,accm_mean,accm_mode,accm_quantile_lower,accm_quantile_max,accm_quantile_median,accm_quantile_min,accm_quantile_ninety_five,accm_quantile_upper,accm_skewness,accm_standard_deviation,accm_sum,accm_variance,amloc_kurtosis,amloc_mean,amloc_mode,amloc_quantile_lower,amloc_quantile_max,amloc_quantile_median,amloc_quantile_min,amloc_quantile_ninety_five,amloc_quantile_upper,amloc_skewness,amloc_standard_deviation,amloc_sum,amloc_variance,an_kurtosis,an_mean,an_mode,an_quantile_lower,an_quantile_max,an_quantile_median,an_quantile_min,an_quantile_ninety_five,an_quantile_upper,an_skewness,an_standard_deviation,an_sum,an_variance,anpm_kurtosis,anpm_mean,anpm_mode,anpm_quantile_lower,anpm_quantile_max,anpm_quantile_median,anpm_quantile_min,anpm_quantile_ninety_five,anpm_quantile_upper,anpm_skewness,anpm_standard_deviation,anpm_sum,anpm_variance,asom_kurtosis,asom_mean,asom_mode,asom_quantile_lower,asom_quantile_max,asom_quantile_median,asom_quantile_min,asom_quantile_ninety_five,asom_quantile_upper,asom_skewness,asom_standard_deviation,asom_sum,asom_variance,auv_kurtosis,auv_mean,auv_mode,auv_quantile_lower,auv_quantile_max,auv_quantile_median,auv_quantile_min,auv_quantile_ninety_five,auv_quantile_upper,auv_skewness,auv_standard_deviation,auv_sum,auv_variance,bd_kurtosis,bd_mean,bd_mode,bd_quantile_lower,bd_quantile_max,bd_quantile_median,bd_quantile_min,bd_quantile_ninety_five,bd_quantile_upper,bd_skewness,bd_standard_deviation,bd_sum,bd_variance,bf_kurtosis,bf_mean,bf_mode,bf_quantile_lower,bf_quantile_max,bf_quantile_median,bf_quantile_min,bf_quantile_ninety_five,bf_quantile_upper,bf_skewness,bf_standard_deviation,bf_sum,bf_variance,cbo_kurtosis,cbo_mean,cbo_mode,cbo_quantile_lower,cbo_quantile_max,cbo_quantile_median,cbo_quantile_min,cbo_quantile_ninety_five,cbo_quantile_upper,cbo_skewness,cbo_standard_deviation,cbo_sum,cbo_variance,change_cost,da_kurtosis,da_mean,da_mode,da_quantile_lower,da_quantile_max,da_quantile_median,da_quantile_min,da_quantile_ninety_five,da_quantile_upper,da_skewness,da_standard_deviation,da_sum,da_variance,dbz_kurtosis,dbz_mean,dbz_mode,dbz_quantile_lower,dbz_quantile_max,dbz_quantile_median,dbz_quantile_min,dbz_quantile_ninety_five,dbz_quantile_upper,dbz_skewness,dbz_standard_deviation,dbz_sum,dbz_variance,df_kurtosis,df_mean,df_mode,df_quantile_lower,df_quantile_max,df_quantile_median,df_quantile_min,df_quantile_ninety_five,df_quantile_upper,df_skewness,df_standard_deviation,df_sum,df_variance,dit_kurtosis,dit_mean,dit_mode,dit_quantile_lower,dit_quantile_max,dit_quantile_median,dit_quantile_min,dit_quantile_ninety_five,dit_quantile_upper,dit_skewness,dit_standard_deviation,dit_sum,dit_variance,dnp_kurtosis,dnp_mean,dnp_mode,dnp_quantile_lower,dnp_quantile_max,dnp_quantile_median,dnp_quantile_min,dnp_quantile_ninety_five,dnp_quantile_upper,dnp_skewness,dnp_standard_deviation,dnp_sum,dnp_variance,dupv_kurtosis,dupv_mean,dupv_mode,dupv_quantile_lower,dupv_quantile_max,dupv_quantile_median,dupv_quantile_min,dupv_quantile_ninety_five,dupv_quantile_upper,dupv_skewness,dupv_standard_deviation,dupv_sum,dupv_variance,fgbo_kurtosis,fgbo_mean,fgbo_mode,fgbo_quantile_lower,fgbo_quantile_max,fgbo_quantile_median,fgbo_quantile_min,fgbo_quantile_ninety_five,fgbo_quantile_upper,fgbo_skewness,fgbo_standard_deviation,fgbo_sum,fgbo_variance,lcom4_kurtosis,lcom4_mean,lcom4_mode,lcom4_quantile_lower,lcom4_quantile_max,lcom4_quantile_median,lcom4_quantile_min,lcom4_quantile_ninety_five,lcom4_quantile_upper,lcom4_skewness,lcom4_standard_deviation,lcom4_sum,lcom4_variance,loc_kurtosis,loc_mean,loc_mode,loc_quantile_lower,loc_quantile_max,loc_quantile_median,loc_quantile_min,loc_quantile_ninety_five,loc_quantile_upper,loc_skewness,loc_standard_deviation,loc_sum,loc_variance,mlk_kurtosis,mlk_mean,mlk_mode,mlk_quantile_lower,mlk_quantile_max,mlk_quantile_median,mlk_quantile_min,mlk_quantile_ninety_five,mlk_quantile_upper,mlk_skewness,mlk_standard_deviation,mlk_sum,mlk_variance,mmloc_kurtosis,mmloc_mean,mmloc_mode,mmloc_quantile_lower,mmloc_quantile_max,mmloc_quantile_median,mmloc_quantile_min,mmloc_quantile_ninety_five,mmloc_quantile_upper,mmloc_skewness,mmloc_standard_deviation,mmloc_sum,mmloc_variance,noa_kurtosis,noa_mean,noa_mode,noa_quantile_lower,noa_quantile_max,noa_quantile_median,noa_quantile_min,noa_quantile_ninety_five,noa_quantile_upper,noa_skewness,noa_standard_deviation,noa_sum,noa_variance,noc_kurtosis,noc_mean,noc_mode,noc_quantile_lower,noc_quantile_max,noc_quantile_median,noc_quantile_min,noc_quantile_ninety_five,noc_quantile_upper,noc_skewness,noc_standard_deviation,noc_sum,noc_variance,nom_kurtosis,nom_mean,nom_mode,nom_quantile_lower,nom_quantile_max,nom_quantile_median,nom_quantile_min,nom_quantile_ninety_five,nom_quantile_upper,nom_skewness,nom_standard_deviation,nom_sum,nom_variance,npa_kurtosis,npa_mean,npa_mode,npa_quantile_lower,npa_quantile_max,npa_quantile_median,npa_quantile_min,npa_quantile_ninety_five,npa_quantile_upper,npa_skewness,npa_standard_deviation,npa_sum,npa_variance,npm_kurtosis,npm_mean,npm_mode,npm_quantile_lower,npm_quantile_max,npm_quantile_median,npm_quantile_min,npm_quantile_ninety_five,npm_quantile_upper,npm_skewness,npm_standard_deviation,npm_sum,npm_variance,obaa_kurtosis,obaa_mean,obaa_mode,obaa_quantile_lower,obaa_quantile_max,obaa_quantile_median,obaa_quantile_min,obaa_quantile_ninety_five,obaa_quantile_upper,obaa_skewness,obaa_standard_deviation,obaa_sum,obaa_variance,osf_kurtosis,osf_mean,osf_mode,osf_quantile_lower,osf_quantile_max,osf_quantile_median,osf_quantile_min,osf_quantile_ninety_five,osf_quantile_upper,osf_skewness,osf_standard_deviation,osf_sum,osf_variance,pitfc_kurtosis,pitfc_mean,pitfc_mode,pitfc_quantile_lower,pitfc_quantile_max,pitfc_quantile_median,pitfc_quantile_min,pitfc_quantile_ninety_five,pitfc_quantile_upper,pitfc_skewness,pitfc_standard_deviation,pitfc_sum,pitfc_variance,rfc_kurtosis,rfc_mean,rfc_mode,rfc_quantile_lower,rfc_quantile_max,rfc_quantile_median,rfc_quantile_min,rfc_quantile_ninety_five,rfc_quantile_upper,rfc_skewness,rfc_standard_deviation,rfc_sum,rfc_variance,rogu_kurtosis,rogu_mean,rogu_mode,rogu_quantile_lower,rogu_quantile_max,rogu_quantile_median,rogu_quantile_min,rogu_quantile_ninety_five,rogu_quantile_upper,rogu_skewness,rogu_standard_deviation,rogu_sum,rogu_variance,rsva_kurtosis,rsva_mean,rsva_mode,rsva_quantile_lower,rsva_quantile_max,rsva_quantile_median,rsva_quantile_min,rsva_quantile_ninety_five,rsva_quantile_upper,rsva_skewness,rsva_standard_deviation,rsva_sum,rsva_variance,saigv_kurtosis,saigv_mean,saigv_mode,saigv_quantile_lower,saigv_quantile_max,saigv_quantile_median,saigv_quantile_min,saigv_quantile_ninety_five,saigv_quantile_upper,saigv_skewness,saigv_standard_deviation,saigv_sum,saigv_variance,sc_kurtosis,sc_mean,sc_mode,sc_quantile_lower,sc_quantile_max,sc_quantile_median,sc_quantile_min,sc_quantile_ninety_five,sc_quantile_upper,sc_skewness,sc_standard_deviation,sc_sum,sc_variance,total_abstract_classes,total_cof,total_eloc,total_loc,total_methods_per_abstract_class,total_modules,total_modules_with_defined_attributes,total_modules_with_defined_methods,total_nom,ua_kurtosis,ua_mean,ua_mode,ua_quantile_lower,ua_quantile_max,ua_quantile_median,ua_quantile_min,ua_quantile_ninety_five,ua_quantile_upper,ua_skewness,ua_standard_deviation,ua_sum,ua_variance,uaf_kurtosis,uaf_mean,uaf_mode,uaf_quantile_lower,uaf_quantile_max,uaf_quantile_median,uaf_quantile_min,uaf_quantile_ninety_five,uaf_quantile_upper,uaf_skewness,uaf_standard_deviation,uaf_sum,uaf_variance,uav_kurtosis,uav_mean,uav_mode,uav_quantile_lower,uav_quantile_max,uav_quantile_median,uav_quantile_min,uav_quantile_ninety_five,uav_quantile_upper,uav_skewness,uav_standard_deviation,uav_sum,uav_variance
# #  java,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,1,1,1,1,1,1,1,1,0,0,2,0,0,8.125,,5.6875,13,8.125,3.25,13,10.5625,0,6.89429111656884,16.25,47.53125,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0.75,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,,1.5,3,2,1,3,2.5,0,1.4142135623731,4,2,0,13,13,13,13,13,13,13,13,0,0,26,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,8.5,,6.25,13,8.5,4,13,10.75,0,6.36396103067893,17,40.5,0,1.5,,0.75,3,1.5,0,3,2.25,0,2.12132034355964,3,4.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2.5,,1.75,4,2.5,1,4,3.25,0,2.12132034355964,5,4.5,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,2,,1.5,3,2,1,3,2.5,0,1.4142135623731,4,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,5.5,,4.25,8,5.5,3,8,6.75,0,3.53553390593274,11,12.5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0.5,,0.25,1,0.5,0,1,0.75,0,0.707106781186548,1,0.5,0,0.5,28,26,0,2,1,2,5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
# # '
# #           matches '(?^u:---|\-\-\-)'
# 1..2
Use of uninitialized value $got in numeric eq (==) at (eval in cmp_ok) t/features/step_definitions/analizo_steps.pl line 113.
Use of uninitialized value $val in addition (+) at /usr/share/perl/5.24/Test/Builder.pm line 963.
#   Failed test '         Then analizo must report that module main has cbo = 1'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/metrics/coupling-between-objects.feature line 9.
# ok 1 - Starting to execute step: analizo must report that module main has cbo = 1
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 113.
# #          got: undef
# #     expected: 1
# 1..2
Use of uninitialized value $got in numeric eq (==) at (eval in cmp_ok) t/features/step_definitions/analizo_steps.pl line 113.
Use of uninitialized value $val in addition (+) at /usr/share/perl/5.24/Test/Builder.pm line 963.
#   Failed test '         Then analizo must report that module main has cbo = 1'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/metrics/coupling-between-objects.feature line 19.
# ok 1 - Starting to execute step: analizo must report that module main has cbo = 1
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 113.
# #          got: undef
# #     expected: 1
# 1..2
Use of uninitialized value $got in numeric eq (==) at (eval in cmp_ok) t/features/step_definitions/analizo_steps.pl line 113.
Use of uninitialized value $got in numeric eq (==) at (eval in cmp_ok) t/features/step_definitions/analizo_steps.pl line 113.
Use of uninitialized value $val in addition (+) at /usr/share/perl/5.24/Test/Builder.pm line 963.
#   Failed test '         Then analizo must report that module cc1 has accm = 1'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/metrics/cyclomatic_complexity.feature line 9.
# ok 1 - Starting to execute step: analizo must report that module cc1 has accm = 1
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 113.
# #          got: undef
# #     expected: 1
# 1..2
#   Failed test '         Then analizo must report that "module1" depends on "module2"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/graph/modules.feature line 5.
# ok 1 - Starting to execute step: analizo must report that "module1" depends on "module2"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 88.
# #                   'digraph callgraph
# # {
# # 
# #   /* list of nodes */
# #   "module1_8c";
# #   "module2_8c";
# #   "module3_8h";
# # 
# #   /* list of edges */
# #   "module1_8c" -> "module2_8c" [label = "2",style = "solid"];
# #   "module1_8c" -> "module3_8h" [label = "2",style = "solid"];
# # }
# # '
# #     doesn't match '(?^u:"module1" -> "module2")'
# 1..2
Use of uninitialized value in concatenation (.) or string at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 39.
#   Failed test '         Then analizo must report that "module1::main()" depends on "module3::variable"'
#   at /usr/share/perl5/Test/BDD/Cucumber/Harness/TestBuilder.pm line 87.
#   in step at t/features/graph/plain.feature line 6.
# ok 1 - Starting to execute step: analizo must report that "module1::main()" depends on "module3::variable"
# not ok 2
# #   Failed test at t/features/step_definitions/analizo_steps.pl line 88.
# #                   'digraph callgraph
# # {
# # 
# #   /* list of nodes */
# #   "module1_8c::main()" [group="module1_8c"];
# #   "module2_8c::say_bye()" [group="module2_8c"];
# #   "module2_8c::say_hello()" [group="module2_8c"];
# #   "module3_8h::callback()" [group="module3_8h"];
# #   "module3_8h::variable" [group="module3_8h"];
# # 
# #   /* list of edges */
# #   "module1_8c::main()" -> "module2_8c::say_bye()" [style = "solid"];
# #   "module1_8c::main()" -> "module2_8c::say_hello()" [style = "solid"];
# #   "module1_8c::main()" -> "module3_8h::callback()" [style = "solid"];
# #   "module1_8c::main()" -> "module3_8h::variable" [style = "dashed"];
# # }
# # '
# #     doesn't match '(?^u:"module1\:\:main\(\)" -> "module3\:\:variable")'
# 1..2
# Looks like you failed 12 tests of 690.

```