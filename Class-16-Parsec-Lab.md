# Parsec Lab

## Interoperating with LHM
If you define `Parser a` where the monad it is parameterized by is IO, e.g.
    Parser a = ParsecT String () IO a 
then you can avoid a case analysis of functions like `LHM.parseExp`, you can use `liftEither`, e.g.,

    parseExp :: String -> Parser Exp
    parseExp = liftEither . LHM.parseExp

Or, for a more complex example, akin to the one from class,

    do s <- manyTill anyChar (space >> symbol lexer "where")
       e <- liftEither $ LHM.parseExp s
       return $ ExpWrapper e

Otherwise, you can specify a similar function to `liftEither` using MonadFail:
    
    failEither :: (MonadFail m) => Either String a -> m a
    failEither (Left err) = fail err
    failEither (Right a)  = return a

## Complete Implementation
The [full implementation is done](https://github.com/150PLD-Fall2019/Exemplars/tree/master/ic16) and ready for you to look at. testing instructions are in the `README.md`.
    
### PrintF style debugging
`Debug.Trace` exposes a function `trace :: String -> a -> a`, which for testing purposes prints the string to IO without being in the IO monad (~sCaNdALoUs~).
The complete implementation contains a monadic printF `traceM :: (Monad m) => String -> m ()` for you to use, feel free to copy it into your own projects to help you debug. Usages are commented out, but you can uncomment them from the key points in the parser to see what the parser is doing when we run it.
