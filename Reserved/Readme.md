## Reserved Keywords in Shell
In Bash scripting, Reserved keywords are special words that are built into the shell and already have a fixed meaning.
You cannot use them freely as variable names or function names because the shell uses them to understand your script’s structure.

In simple words:

Reserved keywords are words that Bash keeps for itself to control how a script runs.

there are several reserved keywords that have special meanings and are used for control flow, variable assignment, and other functionalities. Here's a list of some of the most commonly used reserved keywords in Bash :

First we categorize, then we decide what to learn deeply.

1. 🔀 Conditional & Decision Making
   Used for logic and branching.
    if
    then
    else
    elif
    fi
    [[
    ]]
    case
    esac
   Purpose:Control flow based on conditions.
2. 🔁 Loops & Iteration
   Used for repetition.
    for
    while
    until
    do
    done
    break
    continue
    Purpose:Repeat tasks, automation, batch processing.
3. 🧩 Functions
    function
    return
    Purpose:Create reusable blocks of code.
4. 📤 Script Control & Execution
    exit
    exec
    source or .
    eval
   Purpose:Control how scripts start, stop, and run other scripts.
5. 📦 Variables & Environment
    unset
    readonly
    declare
    $IFS
   Purpose: Variable handling and environment behavior.
6. 🧮 Arithmetic & Expressions
    ((
    ))
    $(( ))
   Purpose:Math operations inside scripts.
7. 🧪 Special Parameters / Script Arguments
    $0 → Script name
    $1, $2 ... $n → Argument
    $@ → All arguments separately
    $* → All arguments as one
    $# → Argument count
    $? → Last command exit code
    $$ → Current process ID
    $! → Last background PID
    Purpose:
    Used heavily in DevOps automation.
8. 🛠 Command Substitution
    `command`
    $(command)
    Purpose:
    Use output of one command inside another.

9. 🧷 Process Handling
    & → Run in background
    trap → Handle signals
    Purpose:
    Process management & cleanup.

10. 🧾 Redirection & Pipelines

    |
    \
    ;
    Purpose:
    Chain commands and control execution order.

11. 🧹 Wildcards & Pattern Matching
    *
    ?
    []
    Purpose:
    File matching and filtering.

12. 💬 Comments & Null Commands
    # → Comment
    : → Null command (does nothing)

13. 🐚 Shebang
    #!
    Purpose:
    Select interpreter.

14. 🎯 Option Parsing
    getopts
    shift
    Purpose:
    CLI tools & professional scripts.

15. 🧠 Bash Environment Info
    $RANDOM
    $LINENO
    $BASH_VERSION
    $HOME
    Purpose:
    System info and debugging.

Now we reduce fear:

Out of all these categories, only these 6 are mandatory to master first:
Conditionals
Loops
Arguments & special variables
Script execution (exit, $?, source)
Arithmetic
Background processes (&, $!, $$)

Everything else is secondary and can be learned gradually.