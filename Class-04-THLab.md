# Template Haskell in class Exercise

```
update :: Int -> Int -> Q Exp
update n m = do
  tupNames <- mapM (newName . ("y" ++ ) . show) [0 .. n-1]
  varname = newName "z"
  let vars = map VarP tupNames
  return $
    LamE [TupP vars, VarP varname] $
     TupE (map VarE (take m tupNames) ++ (varname : (drop tupNames)))
```