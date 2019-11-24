Tutorial video: https://youtu.be/e04RWQT3XXY  
Example code: https://github.com/jingqiyang/cat-dsl  
Thanks Matt for all the help in office hours!

If you want to make it so that the language user can write their program in an entirely separate file, instead of in quasiquotes in Haskell, watch the video above or read the instructions below!

## Process

### 1. Write a script that sets an environment variable to the first command line argument
The file will look something like this:
```
#!/bin/bash
stack clean --full
INPUT_FILE=$1 stack build
```
To compile their program, your language user will run this script with their program's file name as a command line argument. What this does is make Haskell recompile main, then set the filename as an environment variable for the duration of the call to `stack build`.

It's annoying to figure out how to pass command line arguments that Haskell can use at compile-time, so this is the simple work-around. Your quasiquoter module then can run IO at compile-time and retrieve the file name from the environment variable.

You need to call `stack clean --full` so that the Haskell compiler recompiles every time. Otherwise, it will see the empty main program we're about to write and skip compiling.

Don't forget to mark as executable: `chmod 775 <your-compile-script>.sh`  
To compile and run at once, just add the line `stack exec <your-dsl-executable>`

### 2. Change the quasiquoter module to parse input from the user's file instead of the input inside the quasi quotes
#### Version 1: Q Exp
If your code generator generates a Q Exp, then you probably have some function in your quasiquoter module that takes a string and generates a Q Exp. For example:
```haskell
yourdsl :: QuasiQuoter
yourdsl = QuasiQuoter parseAndGenCode
                      (error "parse pattern")
                      (error "parse type")
                      (error "parse declaration")

parseAndGenCode :: String -> Q Exp
parseAndGenCode input = do
  loc <- TH.location
  let fileName = TH.loc_filename loc
  let (line, column) = TH.loc_start loc

  case yourdslParse fileName line column input of
    Left err -> unsafePerformIO $ fail $ show err
    Right x  -> yourdslCodeGen x
```

Write a new function that generates a list of declarations instead. It can ignore the input string:
```haskell
makeDec :: String -> Q [Dec]
makeDec _ = do
```

In this new function, you will need the template haskell `runIO` function, and the System.Environment `lookupEnv` function. The [`runIO` function](https://hackage.haskell.org/package/template-haskell-2.15.0.0/docs/Language-Haskell-TH.html#v:runIO) allows you to run IO computations at compile-time. The IO computation that you need is [`lookupEnv`](https://hackage.haskell.org/package/base-4.12.0.0/docs/System-Environment.html#v:lookupEnv), which you will use to look up the string stored under the environment variable you used in the shell script:
```haskell
  maybeArgs <- TH.runIO $ lookupEnv "INPUT_FILE"
  case maybeArgs of
    Nothing -> fail "Wrong number of arguments"
    Just filename -> do
```

This will give you back the file name, which you will then read with `readFile` and save in a string. This string (I called it `program` below) is the replacement to the input string inside quasiquotes in your embedded DSL. However, you also need to check if the filename is an empty string, in case no command arguments are passed, but the environment variable still saves a default value of empty string:
```haskell
      when (filename == "") (fail "No file")
      program <- TH.runIO $ readFile filename
```

Finally, return a `Q [Dec]` by declaring main inside quasiquotes. Call your old function that generates a Q Exp, and splice that in at compile-time so the runtime code is generated at compile-time.
```haskell
      [d| main = $(parseAndGenCode program) |]
```

Update your quasiquoter to use the new `makeDec` function. You can also remove your old function from the quasiquoter:
```haskell
yourdsl = QuasiQuoter (error "parse expression")
                      (error "parse pattern")
                      (error "parse type")
                      makeDec
```

Overall, it should look like this:
```haskell
yourdsl :: QuasiQuoter
yourdsl = QuasiQuoter (error "parse expression")
                      (error "parse pattern")
                      (error "parse type")
                      makeDec

parseAndGenCode :: String -> Q Exp
parseAndGenCode input = do
  loc <- TH.location
  let fileName = TH.loc_filename loc
  let (line, column) = TH.loc_start loc

  case yourdslParse fileName line column input of
    Left err -> unsafePerformIO $ fail $ show err
    Right x  -> yourdslCodeGen x


makeDec :: String -> Q [Dec]
makeDec _ = do
  maybeArgs <- TH.runIO $ lookupEnv "INPUT_FILE"
  case maybeArgs of
    Nothing -> fail "Wrong number of arguments"
    Just filename -> do
      when (filename == "") (fail "No file")
      program <- TH.runIO $ readFile filename
      [d| main = $(parseAndGenCode program) |]
```

#### Version 2: Q [Dec]
If you don't have a function that takes a string and generates a `Q Exp`, and instead only have a function that takes a string and generates a `Q [Dec]`, the only difference is the last line of code. Instead of making a new quasiquoted declaration, just update the quasiquoter and call your old function on the input program:
```haskell
...
makeDec _ = do
      ...
      program <- TH.runIO $ readFile filename
      parseAndGenCode program
```

### 3. Change the Main module and put the program in a separate file
Now since the quasiquoter will ignore the input string inside quasiquotes, your Main module can look like this:
```haskell
[yourdsl| |]
```

You can put your actual program in a separate file, and compile with `./<your_compile_script>.sh <program_file_name>`  
Run with `stack exec <your-dsl-executable>`