Processing manager
------------------
Processing manager is a major component in the processing of a HLASM source file. It decides which stream of statements is to be processed and how statements are going to be processed. It contains components responsible for instruction interpretation as well as instruction format validation.

Nature of the HLASM source interpretation requires that various parsers and code generators interlace to implement semantics of all instructions. Processing manager performs this by maintaining 2 sets of active generators (“providers”) and consumers (parsers, “processors”) and executing them on demand, in an interleaved manner.

<img src="img/processing_manager_arch.svg" alt="The architecture of Processing manager" />

### Overview

Following objects passed by analyzer serve as an input for the processing manager:

-   *Parser* that provides statements from the processed file. Further on in this chapter, we will refer to the parser as to the *Opencode statement provider*.

-   *HLASM context tables* that hold current state of the parsed code.

-   *Library data* defining the initial state of the manager (whether the file is copy member, macro definition, etc.; see \[lab06:lib_data\]).

-   *Name* of the processed file.

-   *Parse library provider* to solve source file dependencies.

-   *Statement fields parser* for parsing yet unresolved statement fields.

-   *Processing tracer* for tracing processed statements (see \[macro_tracer\]).

### Composition

As the processing of the HLASM source file is rather complicated, we define a complex set of abstraction objects over the complicated assembling of HLASM language:

- **Statement provider**
(see \[lab06:sect_prov\]) is able to produce `statement` structures. Its functionality is to provide statements from its various statement sources (e.g., a source file for Opencode provider, a macro/copy definition for Macro/Copy provider).

- **Statement processor**
(see \[lab06:sect_proc\]) is an object that takes statement structures from a provider. Then, it performs a specific action with the acquired statement; namely, stores it into macro/copy definition (*Macro/Copy processor*) or looks for sequence symbol (*Lookahed processor*) or performs contained instruction (*Opencode processor*).

- **Instruction processors**
(see \[lab06:instr_proc\]) help opencode statement processor in performing actions with the instructions contained in a statement. Each one of four instruction processors (Macro, Assembler, Machine and Conditional Assembly IP) processes separate sub-set of a broad set of HLASM instructions.

- **Instruction format validators**
(see \[checker\]) are used by instruction processors. As an input, they take operands of an instruction and serve to validate their correctness.

Processing manager encapsulates above mentioned objects and determines which processor/provider will be used next (see \[fig06:proc_mngr\]).

### The main loop of manager

Processing manager contains an array of active statement processors and an array of active statement providers. It is in the control of which processor–provider pair currently operates.

The main processing loop works with the currently operating processor and provider. In the loop body, statement provider provides next statement for statement processor that processes it accordingly. The loop breaks when all processors finish work and none of them is active.

When provider ends its statement stream or processor finishes its work, it is replaced with another. The following rules apply:

1.  When a processor finishes its work, the next processor is selected from the array.

2.  When a provider finishes — before the next provider is selected from the array — manager checks whether it triggers the termination of the current processor as well (see *terminal condition* in \[lab06:sect_proc\]). If true, perform rule 1, otherwise the current processor stays active.

### Initial state of manager

During initialization, the manager sets various statement providers and processors as a default. It is very important as it determines the way how the source is processed. The manager determines this from *library data* passed by analyzer.

Library data contain a file name and an enumeration indicating a kind of the file that is being parsed — *processing kind*.

*Ordinary* processing kind states that the file being processed is the main source file (in HLASM called open-code). It is the first file to be processed. With this information, manager initializes all statement providers and *only* opencode processor. This initial state is applied when analyzer has owner semantics.

*Copy* and *Macro* processing kinds state that manager will process source code that contains copy or macro definition respectively. Hence, *only* copy definition processor or macro definition processor is initialized. Also, all statement providers but the macro statement provider are initialized as no macros will be visited nor needed as a statement source when processing new source code. The library data is passed when analyzer has reference semantics.

### Statement Processors

\[lab06:sect_proc\]

The motivation for distinguishing different statement processors was the complexity of HLASM language. There are many cases when the same statements require different processing under different circumstances (e.g. COPY instruction in macro is handled differently than in opencode, or lookahead mode can accept statements that would fail when processed by ordinary processing).

During processing, statement processing kinds can be nested. Hence, statement processors are dynamically assigned to the manager when needed and removed from it when they finish. This happens when the processor encounters specific statement (e.g. statement with a special instruction or non previously defined sequence symbol, see \[tab06:processor_change\]). For this purpose, they use *processing state listener* interface (implemented by processing manager) that tells the manager to change the current processor.

#### Statement structure

Statement consists of *statement fields* — *label field*, *instruction field*, *operands field*, *remark field*. It is used by statement processors and produced by statement providers.

The abstract class *HLASM statement* is the ancestor for all statement related classes. Then, there are abstract classes *deferred statement* and *resolved statement*. Deferred statement has its operand field stored in uresolved — deferred — format (in code stored as string). This statement is created when actual instruction is not yet known prior to the statement creation (see \[lst:def_stmt\]). Resolved statements are complementary to the deferred statements as their instruction — as well as operand format — is known prior to the statement creation.

    *VALUE OF INSTRUCTION IN DEFERRED STATEMENT IS PARAMETER OF MACRO MAC
         MACRO
         MAC      &INSTR
         &INSTR   3(2,0),13      <- deferred statement
         MEND
    	

#### Copy and Macro definition Processors

Both of these statement processors handle statement collecting, forming definition structure and storing it into HLASM context tables. They come into effect when COPY instruction or macro definition is encountered in the source code.

The statements collected inside copy or macro definitions are mainly deferred statements. That is because variable symbols can not be resolved inside the definition and because HLASM allows instruction aliasing (renaming instructions). Therefore, during the processing of a definition, as the instruction field is parsed, the format of its operands is unknown. It is fully deduced when the definition is handed over to the provider and processed by the opencode processor.

However, some statements in the macro and copy definitions forbid aliasing and the operand format can be deduced immediately (e.g. conditional assembly instructions in macro definition). This leads to the processors necessity to ask the provider to retrieve the statement with correct format – accordingly to the deduced one based on the instruction being provided (see \[lab06:proc_stat\]).

#### Lookahead Processor

\[lab06:look\] Lookahead processor is activated when currently processed conditional assembly statement requires a value of undefined ordinary or sequence symbol. It looks through the succeeding statements and finishes when the target symbol is found or when all statement providers finish. Then the processing continues from where the lookahead started.

#### Opencode Processor

\[ord_proc\] The functionality of Opencode processor (`ordinary_processor` class) can be described as follows:

1.  If a model statement is encountered (see \[var_sym\]), it substitutes the variable symbols and resolves the statement.

2.  It checks statement for validity.

3.  It performs instruction by updating HLASM context tables with the help of *instruction processors*.

4.  It is passed *processing tracer* by the manager. Each time a statement is processed by opencode processor, it triggers processing tracer. The tracer serves as a listener pattern used by *Macro tracer* (see \[macro_tracer\]).

In the \[tab06:processor_change\], we can see that it does not have a field that starts Opencode processor. That is because this processor is set as a default by the manager. Further, Copy processor does not finish itself during its work as it can only be finished by its *terminal condition* (see \[tab06:term_cond\]).

Terminal condition can be triggered by a finishing provider. It indicates that the processor needs to finish its work when a specific provider exhausted its statement stream.

| **Processor** | END instruction  | COPY instruction    | MACRO instruction    | MEND instruction    | undefined symbol |
|:--------------|:---:|:---:|:---:|:---:|:---:|
| **Opencode**  | finish | start Copy | start Macro | continue | start Lookahead |
| **Copy**      | continue | continue | continue | continue | continue |
| **Macro**     | continue | start Copy | continue | finish | continue |
| **Lookahead** | finish | start Copy | continue | continue | continue |

### Statement Providers

\[lab06:sect_prov\]

Due to the macro definitions, copy file includes and statement generation, it is difficult to state which statement should be processed next. For this reason, we define abstraction over various sources of statements called *statement providers*.

In contrary to statement processors, statement providers are ordered based on the priority (lower index, greater priority):

1.  Macro definition statement provider

2.  Copy definition statement provider

3.  Opencode statement provider

In each iteration of processing manager (see \[lab06:mngr_loop\]), providers are asked whether they have statements to provide based on the ordering. That is because after each iteration, a provider with greater priority than the previously used one can be activated.

| **Processors** | Macro provider ends | Copy provider ends | Opencode provider ends |
|:---------------|:---:|:---:|:---:|
| **Opencode**   | continue | continue | finish |
| **Copy**       | finish | continue | finish |
| **Macro**      | finish | continue | finish |
| **Lookahead**  | finish | continue | finish |

For the main loop to be correctly defined, the end of opencode provider triggers terminal condition for all statement processors. Hence, when opencode provider finishes then all the processors finish as well and the processing ends (see \[tab06:term_cond\]).

#### Statement passing

In HLASM language, it is difficult to parse statements into one common structure due to its *representational ambiguity*; the major difference between operand fields of different instruction formats. Moreover, when parsing statements, the instruction format can be yet unknown. Therefore, operand fields are stored as strings. This means that during statement passing when instruction format is deduced, the provider has responsibility to produce correct statement format. The following steps are applied in the statement passing (also see \[fig06:process_next\]):

1.  Provider retrieves the instruction field part of the statement.

2.  Provider calls processor method `get_processing_status` with instruction field as a parameter.

3.  Return value of the call determines the required format of the operand field for the processor; the whole statemement can be retrieved correctly.

4.  Provider returns statement with correct format to the processor.

<img src="img/process_next.svg" alt="The process of statement passing." width="491" />

#### Copy and Macro definition Provider

These providers are activated when COPY instruction copies a file into the source code or when a macro is visited, respectively. They provide a sequence of statements to an arbitrary processor until all statements from the copy or macro definition are provided. After that, if there is no nested invocation, a provider with lower priority is selected.

To avoid infinite macro recursion, HLASM language itself has a restriction for the level of nested macro invocation depending on the complexity of nested macros. We set the limit to 100 as it suffices in all tested code.

For COPY members, recursion is forbidden.

#### Opencode Provider

Opencode provider is active as long as there are statements in the source file. It retrieves statements from the source code with help of lexer and parser (see \[lab06:parser\]).

### Statement field parser

\[lab06:field_parser\]

Statement field parser is an interface passed to the statement providers by processing manager. It is implemented by the parser (see \[lab06:parser\]).

At first, it is used during statement passing. In some cases provider is requested a specific format of a string-stored statement. The string is re-parsed with the according format. Then the field is returned back to the statement provider.

Another use of field parser is in opencode processor as model statements are resolved there. After variable symbol substitution, the resulting string field is re-parsed with field parser.

### Instruction processors

\[lab06:instr_proc\]

Opencode processor divides processing of HLASM instruction types into several *instruction processors*. Each processor is responsible for processing instructions that belong to one instruction type.

As a format of some instruction kinds can be rather complicated, instruction processors contain *Instruction format validators* (see \[checker\]). They check the statement to validate the correctness of used operand format as well as the correctness of the actual operand values.

During the instruction processing, processors work with HLASM *expressions* (see \[ca_expr:logic\], \[mach_expr\]). They need to be evaluated to correctly perform the processing.

There are four specialized instruction processors:

Macro IP  
looks up for macro definition in HLASM context tables and calls it.

Assembler and Machine IP  
processes assembler and machine instructions (see \[asm_instrs\] \[mach_instr\]) to retain consistency in HLASM context tables.

Conditional assembly IP  
executes conditional assembly instructions (see \[ca_instr\]).

See the current list of processed instruction in \[tab06:instr_proc\].

| **IP**                   |                         **Processed instructions**|
|:-------------------------|--------------------------------------------------:|
| **Assembler**            |  \*SECT, COM, LOCTR, EQU, DC, DS, COPY, EXTRN, ORG|
| **Machine**              |               *Instruction format validation only*|
| **Macro**                |                                              *ANY*|
| **Conditional Assembly** |    SET\*, GBL\*, ANOP, ACTR, AGO, AIF, MACRO, MEND|

HLASM differentiates two kinds of expressions: *Conditional Assembly* (CA) and *Machine* expressions. CA expressions appear in conditional assembly, which is processed during compilation. Machine expressions are used with assembler and machine instructions.

#### CA Expressions

\[ca_expr:logic\]

HLASM evaluates CA expressions during assembly generation. For further details, refer to the \[ca_instr\].

We employ the ANTLR 4 Parse-Tree Visitors during the expression evaluation. For further detail on ANTLR, refer to \[antlr\].

In this section, we address the representation and functionality of the expressions themselves. Coupling the expressions with grammar and their evaluation in context is further discussed in \[ca_expr:eval\].

HLASM CA expression is conceptually similar to the expressions in other languages: they support unary and binary operators, functions, variables and literals. Evaluation of expressions is further reviewed in \[ca_expr:eval\]. In HLASM, each expression has a type. *Arithmetic*, *Logic*, *Character* expressions are supported. We implement the logic in the following classes:

`expression`  
A pure virtual class that defines a shared interface, operators, and functions. The class also implements evaluation logic for terms and factors.

`diagnostic_op`  
The concept of *diagnostics* is fundamental. During the evaluation of an expression, an error can occur (syntactic or semantic). Hence, we try to improve the user experience by reporting diagnostics. Each instance of `expression` has a pointer to `diagnostic_op` associated to it. If the pointer is `null`, it is considered error-free. During the evaluation of a child expression, the parent checks for errors and propagates the error upwards. Checking and propagating of an error is implemented by `copy_return_on_error` macro, which one should call immediately before the creation of a new expression during evaluation.

The `expression` class implements the evaluation as follows: A `std::deque` of `expression` pointers is passed. The evaluation iterates the list from left to right. Functions, binary, and unary operators consume the rest of the deque.

Some expression symbols can be either HLASM keywords or variable identifiers (see example in \[lst:example_ca_expr\]). Therefore, the resolution of symbols is complicated and cannot be done straight, but instead during the evaluation-time. The order of the expression’s terms and the previous evaluation context is crucial for the disambiguation.

<!-- -->
        name        operation   operands
    	
        AND         EQU         1
        NOT         EQU         0
                    AIF         (NOT AND AND AND).LAB   <- EVALUATES TO (!1 & 1)

`keyword_expression`  
Helper class that represents HLASM keywords in expressions. It determines a keyword type from a string, containing its arity (unary, binary) and priority.

`logic_expression`  
Represents a boolean expression.

`arithmetic_expression`  
Represents an arithmetic expression.

`arithmetic_logic_expr_wrapper`  
HLASM language supports expressions with operands of mixed types. For more straightforward and readable use of arithmetic and logical expressions, this class wraps them under one class.

`character_expression`  
Represents a character expression.

`ebcdic_encoding`  
This class defines a custom EBCDIC literal and provides helper functions for conversion between EBCDIC and ASCII. EBCDIC is a character encoding used in the IBM mainframe. It has a different layout than ASCII.

<img src="img/ebcdic.png" alt="EBCDIC layout. Taken from https://i.stack.imgur.com/h3u5A.png."/>

`error_messages`  
It is a static class with list of all `diagnostic_op` that can be generated from expressions.

#### CA expression evaluation

\[ca_expr:eval\]

In the previous section, we described the representation of the CA expressions themselves. In this section, we explain the coupling of CA expressions with grammar via visitor.

The `expression_evaluator` encapsulates the coupling logic between the grammar and the expression logic. That is, the evaluator has a notion about grammar, which translates into C++ expression logic.

The top-level expression first gathers a list of space-separated expressions. The evaluation must be done using a list from left to right (not using a tree) as any token may be a keyword (such as `AND` operator) or variable identifier, depending on a position in an expression (using language keywords as identifiers is allowed in HLASM). For a better understanding, see \[lst:example_ca_expr\]. `expression::evaluate` provides the disambiguation (see \[ca_expr:logic\]).

During its work, evaluator substitutes variable and ordinary symbols for their values. To know which values to substitute, evaluator is given *evaluation context*. It consists of objects that are required for correct evaluation: *HLASM context* for symbol values, *attribute provider* for values of symbol attributes that are not yet defined and *library provider* for evaluation of some types of symbol attributes as well.

Lookahead (see \[lab06:look\]) is triggered in conditional assembly expressions when evaluation visits yet undefined ordinary symbol. As this can be rather demanding operation, expression evaluator uses *expression analyzer*. It looks for all the undefined symbol references in expression and collects them to a common collection. Then, the lookahead is triggered to look for all references in the collection. Hence, it is triggered once per expression rather than any time an undefined symbol reference is found.

#### Machine expressions

\[mach_expr\]

In HLASM, machine expressions are used as operands of machine and assembler instructions. Their result may be a simple absolute number or an address.

We use a standard infix tree representation of expressions. There is an interface `machine_expression` which is implemented by several classes that represent operators and terms. Each binary operator holds two expressions — left and right operands. Terms are leaf classes that do not hold any other expressions and directly represent a value. There are several classes representing different terms valid in machine expressions:

-   `mach_expr_constant` represents simply a number.

-   `mach_expr_symbol` represents an ordinary symbol.

-   `mach_expr_data_attr` represents attribute of a symbol (e.g. `L’SYM` is length of symbol `SYM`)

-   `mach_expr_location_counter` represents location counter represented by asterisk in expressions.

-   `mach_expr_self_def` represents self defining term (e.g. `X’1F’`)

shows an example representation for one concrete expression.

<img src="img/mach_expr_example.svg" alt="Example representation of the machine expression (A-4)+L’B." />

Machine expressions are also able to evaluate the expressions they represent. The evaluation is done in a recursive manner. It is fairly simple when there are no symbols used in the expression — each node in the tree simply computes the result with basic arithmetic operations.

However, the process can get tricky since expressions may contain e.g. `mach_expr_symbol` whose value is dependant on symbols defined in other parts of source code. Moreover, result of a machine expression may be an absolute value (a number) or relocatable value (an address). The process of symbols resolution is explained in \[symbol_dependency_tables\].
