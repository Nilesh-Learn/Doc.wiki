As IS Cast typeof 

1. As -> if conversion fails returns null and no exception 
`IList<int> indexable = numbers as IList<int>;`

2. Case -> Throws error on conversion failure. 
`IList<int> list = (IList<int>)numbers;` 

3. Is -> Boolean 

4. Typeof 
`Console.WriteLine(typeof(Dictionary<,>));`

// Output:
// System.Collections.Generic.Dictionary`2[TKey,TValue]