### Vector not \<0,0,0\>
SecondLife: if (myVector)  
OpenSim: if (myVector != ZERO_VECTOR)

### Is a key:
SecondLife: if ((key)myString)  
OpenSim: if (osIsKey(myString))

### Key not 00000000-0000-0000-0000-000000000000:
SecondLife: if (myKey)  
OpenSim: if (myKey != NULL_KEY)

### Besides a valid UUID, it's possible for a key to be ""
This has to do with the fact that keys are handles as strings in OpenSim.

### More than one negate expressions:
SecondLife: if (~Expr1 && ~Expr2)  
OpenSim: if ((~Expr1) && (~Expr2))

### Non-zero list:
SecondLife: if (myList)  
OpenSim: if (llGetListLength(myList))

### OSSL replacement for custom StrReplace function:
[[osReplaceString|http://opensimulator.org/wiki/OsReplaceString]]  
There are more interesting functions (reg exp etc)

### Check for empty list:
SecondLife: if (mylist==[])  
OpenSim: if (llGetListLength(mylist)==0)

### Redeclaration of variables within function scope:
integer i = 3;  
for ( ; ; ) {  
    integer i = 4; // throws error in OpenSim  
}

### No cleanup of handles:
llTargetRemove(myHandle);  
In OpenSim doesn't set myHandle to 0

### OpenSim Bug: llMoveToTarget
In OpenSim, when used in more than one script in the same object, triggers at_target and not_at_target in all scripts that have such events. LSL wiki states this should be limited to the script where the llMoveToTarget is used in. We work around this by explicitly checking for the handle and setting it to 0 when unused. For example oc_leash and oc_couple caused conflicts when using the original code.

More to be added..