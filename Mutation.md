//----------------------------------------------  
//------- Mutation Rules - Types ---------------  
//----------------------------------------------  
//------ mutation: if normal char 
// (1) -> empty ("")
// (2) -> blank (" ")
// (3) -> prefix blank (" " + previousValue)
// (4) -> suffix blank (previousValue + " ")
// (5) -> mid blank (previousValue[0:2] + " " + previousValue[2:])
// (6) -> only one char (previousValue[0])
// (7) -> longlong string (strings.Repeat(previousValue, 50)
// (8) -> special char(s) (~!@#$%^&*()_+{}[]<>?)
// (9) -> null
// (10) -> change type (simple, i.e. to float64/bool...)
// (11) -> change type (complex, i.e. object, arrary)
// (12) -> remove this node

//------ mutation: if not normal char -> all number
// (1) -> empty ("")
// (2) -> blank (" ")
// (3) -> not all number (char + previousValue[1:] / previousValue[0:-1] + char)
// (4) -> null
// (5) -> change type (simple, i.e. to float64/bool...)
// (6) -> change type (complex, i.e. object, arrary)
// (7) -> remove this node


//------ mutation: if not normal char -> timestamp/date/time/...
// (1) -> empty ("")
// (2) -> blank (" ")
// (3) -> valid time format (1970/01/01)
// (4) -> valid time format (9999/01/01)
// (5) -> valid time format (1901/01/01)
// (6) -> invalid time format (1901/13/01)
// (7) -> invalid time format ("aaaaaaaa")
// (8) -> null
// (9) -> change type (simple, i.e. to float64/bool...)
// (10) -> change type (complex, i.e. object, arrary)
// (11) -> remove this node


//------ mutation: if not normal char -> email
// (1) -> empty ("")
// (2) -> blank (" ")
// (3) -> valid time format ("xxxxxxxxx" + previousValue)
// (4) -> invalid time format (" " + previousValue / previousValue + " ")
// (5) -> null
// (6) -> change type (simple, i.e. to float64/bool...)
// (7) -> change type (complex, i.e. object, arrary)
// (8) -> remove this node


//------ mutation: if Numeric -> float64
// (1) -> zero (0)
// (2) -> positive (1)
// (3) -> big positve (xxxxx)
// (4) -> negative (-1)
// (5) -> big negative (-xxxx)
// (9) -> null
// (6) -> change type (i.e. to string/float64/bool...)
// (7) -> change type (complex, i.e. object, arrary)

//------ mutation: if bool
// (1) -> true (0)
// (2) -> false (1)
// (3) -> null
// (4) -> change type (i.e. to string/float64/bool...)
// (5) -> change type (complex, i.e. object, arrary)

//------ mutation: if array
// (1) -> empty ([])
// (2) -> one element ([x])
// (3) -> more element (previousValue + [y])
// (4) -> null
// (5) -> change the element type ()
// (6) -> change type (i.e. to string/float64/bool...)
// (7) -> change type (complex, i.e. object, arrary)


//----------------------------------------------
//------- Mutation Rules - Header --------------
//----------------------------------------------
// (1) -> change the existing key/value - based on types
// (2) -> add new key/value
// (3) -> remove key/value (one each time)
// (4) -> remove key/value (all)

//----------------------------------------------
//------- Mutation Rules - QueryString ---------
//----------------------------------------------
// (1) -> change the existing key/value - based on types
// (2) -> add new key/value
// (3) -> remove key/value (one each time)
// (4) -> remove key/value (all)