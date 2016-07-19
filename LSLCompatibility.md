###Vector not \<0,0,0\>

SecondLife: if (myVector)  
OpenSim: if (myVector != ZERO_VECTOR)

###Is a key:

SecondLife: if ((key)myString)  
OpenSim: if (osIsKey(myString))

###Key not 00000000-0000-0000-0000-000000000000:

SecondLife: if (myKey)  
OpenSim: if (myKey != NULL_KEY)

###More than one negate expressions:

SecondLife: if (~Expr1 && ~Expr2)  
OpenSim: if ((~Expr1) && (~Expr2))

###Non-zero list:

SecondLife: if (myList)  
OpenSim: if (llGetListLength(myList))

###OSSL replacement for custom StrReplace function:
[[osReplaceString|http://opensimulator.org/wiki/OsReplaceString]]  
There are more interesting functions (reg exp etc)

More to be added..