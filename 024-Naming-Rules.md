I want to write the codes with good orgnization. So some rules should be introduced.  

ACAK xlsm file naming rule = "ACAK CORE " + Core version + " UC " + UCname + ".xlsm"  
  
key Excel Sheet Name = "core_" + Sheet Name  
Button Name in "core_homepage" = Excel Sheet Name  
key VBA module = "func_core_" + 3 digits number + module name  
Sub / function name in "func_core_010_engine" = "c_" + Sub / function name  
Sub / function name in "func_core_020_ifcamp" = "if_IFon" + Sub / function name  
Sub / function name in "func_core_030_supports" = "cs_" + Sub / function name  
Sub / function name in "func_core_040_actionscamp" = "a_" + Sub / function name

If in future any additional module is added, the module should be named = "func_uncore_" + 3 digits number + module name  
Sub / function name in "func_uncore_XXXXXXXX" = "uc_xxxxxxxxx" or "uc_if_IFonXXXXXXXXX" or "ucs_XXXXXXXXX" or "uc_a_XXXXXXXXX"  

