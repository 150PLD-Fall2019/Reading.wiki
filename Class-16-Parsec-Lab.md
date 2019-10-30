# Parsec Lab

To avoid a case analysis of functions like `LHM.parseExp`, you can use `liftEither`, e.g.,

    parseExp :: String -> Parser Exp
    parseExp = liftEither . LHM.parseExp

Or, for a more complex example, akin to the one from class,

    do s <- manyTill anyChar (space >> symbol lexer "where")
       e <- liftEither $ LHM.parseExp s
       return $ ExpWrapper e