Analyzer
========

The role of the analyzer is to provide a facade over objects and methods to create a simple interface for lexical and semantic processing (analyzing) of a single HLASM source file. The output of the analysis is the basic input of the LSP server.

After the analyzer is constructed, it analyzes the provided source file. As a result, it updates HLASM context tables and provides a list of diagnostics linked to the file, highlighting, list of symbol definitions, etc.

Overview
--------

The analyzer is composed of several sub-components, all required to properly process the file.

**LSP data collector** collects and retrieves all LSP information created while processing the file.

**HLASM context tables** hold information about the context of the processed HLASM source code.

**Lexer–Parser sub-components** simplify the processing interface and ease the use of this component. They are needed to create a source file parser.

**Processing manager** executes the main loop where the file is processed.

LSP data collector is required by Lexer-Parser sub-components. They are composed into the parser object required by processing manager. HLASM context tables are used by the manager and the sub-components as well.

The components together contribute to the proper functionality of the method `analyze`. It processes a provided file and fills LSP data collector from which LSP information can be further retrieved.

### Construction

In order to parse a HLASM file, the analyzer class is constructed with the following parameters:

-   *Name and content of a file.*

-   *Parse library provider* – an object responsible for resolving source file dependencies. The dependencies are only discovered during the analysis, so it is not possible to provide the files beforehand.

-   *Processing tracer* (see \[macro_tracer\]).

When this constructor is used, the analyzer creates HLASM context tables and processes the provided source as an open-code. We say that the analyzer has *owner semantics*; it is the owner of the context tables.

The analyzer provides *reference semantics* as well (holding just a reference of the context tables). The provided source is not treated as an open-code, rather as an external file dependency. The constructor of an analyzer with reference semantics adds the following two parameters to the previous one:

-   *HLASM context tables reference* — belongs to the owning open-code analyzer.

-   *Library data* — states how the dependency file should be treated (see \[lab06:lib_data\]).

This constructor is called within open-code analyzer by its sub-components when they use the *Parse library provider*.

LSP data collector
------------------

\[lsp_data\]

The data collection is necessary to be able to reply to the LSP requests without the need to re-parse. During the parsing process, a component called *LSP info processor* processes and stores this information. The main goal of this component is to collect as much information as possible to provide meaningful and complex replies to the LSP requests while maintaining the memory and parse-time overhead negligible.

*LSP info processor* is invoked after each parsed and processed statement to collect and store the information it needs inside the *LSP context* (part of HLASM context).

### Supported LSP language features

The plugin implements four LSP language features:

- **hover**
The *hover* feature is invoked whenever a user moves his mouse cursor over a symbol for a short period of time. Typically a box with the information about the selected symbol appears right next to it.

- **complete**
The *complete* feature may be triggered by a custom set of events such as typing a specific character. The server responds with a list of possible correct options that can be inserted into the particular position.

- **go_to_definition**
The *go_to_definition* feature is invoked manually from the editor by selecting a symbol and consequently invoking the `go_to_definition` command. The editor “jumps” to the location of the currently selected symbol’s definition by moving the cursor to that location.

- **references**
The *references* feature is invoked in a similar manner as the *go_to_definition* feature. But the results of the *references* feature are displayed as a list of all references to the selected symbol in the project, not just the definition of it.

### Supported HLASM symbols

The symbols, on which the user might call mentioned LSP features, are *instruction symbols*, *variable symbols*, *sequence symbols* and *ordinary symbols*.

The *references* and the *go_to_definition* features are very similar for each symbol type and in most cases work as described above.

However, there are two exceptions to the standard behavior of the *go_to_definition* feature. First, the command jumps to the definition of an instruction symbol only for macros (to the macro definition file). For the built-in instructions, the feature simply jumps to the first occurrence of the instruction. Second, the command used on an ordinary COPY symbol jumps to the corresponding copy file.

On the other hand, the responses to the *hover* and the *complete* features vary for each symbol type and are described in the following tables:

| **Symbol Type** | **Hover contents**                                        |
|:----------------|:----------------------------------------------------------|
|instruction| the type of the instruction, the syntax of its parameters the version (macros only), the documentation|
| variable        | the type of the variable — bool/string/number             |
| sequence        | the position of the definition                            |
| ordinary        | absolute/relocatable, the value, the values of attributes |
| (COPY)          | the name of the copy file                                 |

<br>

| **Symbol Type** | **Trigger Characters, Events**        | **Response**                |
|:----------------|:--------------------------------------|:----------------------------|
|instruction| A-Z,@,$,\# after any number of spaces from the start of the line | built-in HLASM instructions + already used macros|
|variable|&                                       | variable symbols defined before the current line in the current scope|
|sequence|.                                       | sequence symbols defined before the current line   |
| ordinary        | *not implemented*                     | *not implemented*           |

Processing manager
------------------

\[chap:process\] Processing manager is a major component in the processing of a HLASM source file. It decides which stream of statements is to be processed and how statements are going to be processed. It contains components responsible for instruction interpretation as well as instruction format validation.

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

Instruction format validation
-----------------------------

\[checker\] One of the essential ways to provide results of the parsing to the user is through error messages. Many of these messages are created in *Instruction checker* which validates the usage of different kinds of instructions.

Instruction checker is an abstract class for various types of instructions. Its `check` method is being called from the instruction processors \[chap:process\] to check whether the specific instruction is used with correct parameters. As assembler and machine instructions have different formats, we derive separate *assembler* and *machine* checkers from the instruction checker. CA instructions do not have a derived checker class as they are all being checked during their interpretation.

The checkers need an access to the definitions of all possible instructions. These instructions are stored statically inside an object called *instruction*. It consists of 4 different containers:

-   *machine_instructions* is a map of instruction names to machine instruction object, which contains various data such as format, size or vector of instruction’s operands.

-   *mnemonic_codes* maps instruction names to their mnemonic code. The mnemonic codes are simplified versions of specific machine instructions, substituting one of the operands by a default value. The mnemonic code objects provides a list of operands to be substituted along with the original instruction name.

-   *assembler_instructions* is similar to the machine instructions. However, as the assembler instructions do not have formats, these classes only state minimum/maximum number of operands for specific instruction. In \[sub:asm_check\], we explain how the assembler instructions are validated.

-   *ca_instructions* only contains a list of possible CA instructions.

Both assembler and machine checker works in a similar manner:

1.  Either assembler or machine processor calls the `check` method of its respective checker. This method accepts the instruction name, the vector of used operands, the range of statement and the diagnostic collector.

2.  Checker finds the correct instruction based on the provided name and calls the `check` method of its instruction class, along with the same parameters as mentioned above.

3.  The instruction itself compares its possible operands with the used operands.

4.  More validations may be necessary, based on the instruction.

5.  In case of mismatch, a diagnostic is added to the passed diagnostic container.

### Machine instruction checker

All machine instructions have a precisely defined format which makes the validation based on these formats straightforward. Machine instructions checker operates with machine instructions and their mnemonic codes.

The formats are defined by several basic operands such as register or address and state which combination of these operands are acceptable. For example, instruction LR has format RR, which means it accepts only 2 arbitrary (but correct) registers.

<img src="img/org_diagram.svg" alt="Operand diagram for the ORG instruction." />

### Assembler instruction checker

\[sub:asm_check\]

Validation of assembler instructions is more complicated as there are no pre-defined formats for them. Each of them is described by custom operand diagrams, which demonstrate the dependencies and relations between operands of a specific instruction. An example of such diagram for the ORG instruction is shown in \[fig01:check\]. As an addition to the basic operands used for machine instructions, each assembler instruction might have its own operands, called keywords.

Due to these irregularities, we derive instruction-specific classes from assembler instruction class. Each of them implements the `check` method, to provide the customized checking.

#### Data Definition checking

Data definition is a type of operand in HLASM. It represents data that is assembled directly into object code (see \[asm_instrs\]).

Since there are many types of data definition, there is a data definition subcomponent of instruction validation. Whenever any component of the project needs information about a data definition operand, it can use this subcomponent. It analyzes each type of data definition and is able to return its length, attributes and check its validity.

Each type is different and many have special conditions that must be met to be valid. That is why there is an abstract class `data_def_type_base`, which has 38 implementations — one for each type (including type extensions). The types are then available in a static associative map that maps names of types to their representations.

Lexer
-----

Lexer’s responsibility is to read source string and break it into tokens — small pieces of text with special meaning. The most important properties of the lexer:

-   each token has a location in the source text,

-   has the ability to check whether all characters are valid in the HLASM source,

-   can jump in the source file backward and forward if necessary (for implementation of instructions like AGO and AIF). Because of this, it is not possible to use any standard lexing tool, and the lexer has to be implemented from scratch.

As previously mentioned, we designed a custom lexer for HLASM. We had a number of reasons to do so. HLASM language is complex. It was first introduced several decades ago and, during this long time, the language was subjected to development. Such a long time period has made the HLASM language complex. Also, it contains some aggressive features, for example, `AREAD` or `COPY`, that can alter the source code at parse time.

Conventional lexing tools are most often based on regular expressions. As discussed above, there are several difficulties that one must consider while designing lexer for this particular language. A regular expression-based lexer would be too difficult or even impossible to design.

One could match separate characters from the input and let the parser or semantic analysis deal with some of the described problems. This drastic solution would cost performance, as parsers are usually more performance demanding.

### Source file encodings

Source code encodings differ for the used libraries. All strings are encoded in `UTF` as follows:

- `UTF-8` LSP string encoding,

- `UTF-16` offsets (positions in source code) in LSP,

- `UTF-32` ANTLR 4 source code representation.

### Lexer components

<img src="img/lexer_arch.svg" alt="Lexer architecture overview." />

 Note, there are two `input_source`s and there are many `token`s generated. The *AINSERT buffer* has higher priority. Specifically, if the buffer is non-empty, lexer consumes the input from this buffer.
 
 Beside of the custom lexer, we altered ANTLR’s classes `Token`, `TokenFactory` and `ANTLRInputStream` (see \[antlr\]). The reason was to add custom attributes to token that are vital for later stages of the HLASM code analysis (parsing, semantic analyses, etc.). Lexer functionality is implemented in following classes (see \[lexer_arch\]):

- `token`
    implements ANTLR’s class `Token` and extends it by adding properties important for location of the token within the input stream. As the LSP protocol works with offsets encoded in `UTF-16` and ANTLR 4 works with `UTF-32` encoding, we add attributes for `UTF-16` positions too.

    Token does not carry the actual text from the source but instead references the position in code (unlike `CommonToken`). Note that the position of a token is vital for further analysis.

    |                |                                               |
    |:---------------|----------------------------------------------:|
    | **IGNORED**    |   sequence of characters ignored in processing|
    | **COMMENT**    |                          commentary statements|
    | **EOLLN**      |          token signalling the end of statement|
    | **SPACE**      |                           a sequence of spaces|
    | **IDENTIFIER** |                              symbol identifier|
    | **ORDSYMBOL**  |                     Ordinary symbol identifier|
    | **PROCESS**    |                        process statement token|
    | **NUM**        |                                         number|
    | **ATTR**       |  apostrophe that serves as attribute reference|
    | **ASTERISK, SLASH, MINUS, PLUS, LT, GT, EQUALS, LPAR, RPAR** |                              expression tokens|
    | **DOT, COMMA, APOSTROPHE, AMPERSAND, VERTICAL**               |                         special meaning tokens|

    Interesting remark of HLASM language complexity is absence of *string* token (see \[tab06:tokens\]). Lexer does not generate this token due to the existence of model statements (see \[var_sym\]). There, variable symbol can be written anywhere in the statement (even in the middle of the string), what significantly restricts lexer.

- `token_factory`  
produces tokens of previously described custom type `token`.

- `input_source`  
    implements [`ANTLRInputStream`](https://www.antlr.org/api/Java/org/antlr/v4/runtime/ANTLRInputStream.html) which encapsulates source code. This implementation adds API for resetting, rewinding and rewriting input.

    Note the usage of `UTF` encodings: `_data` (source code string) and positions/indices in API are in `UTF-32`; `getText` returns `UTF-8` string.

- `lexer`  
is based on ANTLR’s [`TokenSource`](https://www.antlr.org/api/Java/org/antlr/v4/runtime/TokenSource.html) class. As most lexers, it is also, in principle, a finite state machine. The most important difference compared to conventional FSMs and other lexers is added communication interface that connects the parser and the instruction interpreter with the lexer. Unusual is also input rewinding (to support `AREAD`, for example), lexing from parallel sources (`AINSERT` buffer) and some helper API for subsequent processing stages.

Important functions:

- `nextToken()`  
implements main functionality: lexes and emits tokens. Before lexing, the function uses the right input stream (either the source code or `AINSERT` buffer if not empty). After choosing the right input source, the lexer emits token. HLASM introduces *continuation* symbol (an arbitrary non-blank symbol in the continuation column) that breaks one logical line into two or more source-code lines. The end of one logical line indicates `EOLLN` token. Such token is important for further (syntactic and semantic) analysis.

- `create_token()`  
creates token of given type. The lexer’s internal state gives the position of the token.

- `consume()`  
consumes character from the input stream and updates lexer’s internal state (used in `create_token()`).

- `lex_tokens()`  
lexing of most of the token types.

- `lex_begin()`  
up to certain column, the input can be ignored (can be set in HLASM).

- `lex_end()`  
lexes everything after continuation symbol.

Parser
------

Parser component takes tokens produced by lexer from token stream and recognizes HLASM statements. The parser inherits from the HLASM recognizer generated by ANTLR (see \[antlr\]) to provide further operations.

### Parser workflow

Parser (in code referenced as `parser_impl`) implements opencode statement provider interface. This means that, according to the statement passing in \[lab06:proc_stat\], parser needs to parse each statement in *two steps*:

1.  Parser calls rule `label_instr`. It parses label and instruction fields into respective structures. The operand and remark field is stored as a string.

2.  After retrieving the processing format, the parser selects corresponding rule to parse operands. With the rule, it parses remaining string from the previous step.

For the means of parsing remaining strings, parser subcomponent contains actually *two parsers*. The first one parses statement after statement from a source file. The second parses the operands from the string passed by the first parser.

To achieve operands having correctly set ranges prior to the source file rather than to the passed string, the parser uses *Range provider*. It helps the second parser to have ranges of reparsed operands consistent with the ranges of other fields. It is initialized with the begin location of operand field in the statement and all ranges furtherly created in parsing are adjusted to have correct boundaries.

### Statement structure

During parsing of a statement, several structures are created and collected. They are `label_si, instruction_si, operand_si, remark_si` (*si* as semantic information). They are collected with `collector` and built into `statement_si` structure.

Label and instruction structures can contain either identifier of a symbol or — when in model statement — concatenation of strings and variable symbols. Remark field is simply just a string as it serves as a commentary statement field. Operand field contains list of operands used in the statement. They can be of several formats.

#### Operand formats

The statement processor can request parser to retrieve statements with this operand formats:

-   *machine/assembler/conditional assembly/macro* – instruction operands. Each type of instruction has its specific format.

-   *model* – operands for model statements. It is a chain of strings and variable symbols.

-   *deferred* – operands with not yet known format. Stored as a string.

Each operand format has corresponding *operand structure*. They all inherit abstract `operand` and each have various children for different kinds of the operand format (see \[fig06:operand_arch\]). Assembler and Machine operand structures inherit from *Evaluable operand*. It is a common structure for operand objects that are composed of resolvable objects (see \[symbol_dependency_tables\]).

<img src="img/operand_arch.svg" alt="Operand structure inheritance." />

#### Concatenation structures

A model statement is a statement that contains a variable symbol in any of the statement fields. This variable symbol is further to be substituted by an arbitrary string and then re-parsed. Hence, the field is formed by concatenating individual sub-fields, which are represented by specialized structures. The concatenation can be further evaluated to produce the final string.

The helper structures are:

-   `char_str` – a character string.

-   `var_sym` – a substitutable variable symbol.

-   `dot`, `equals` – characters with special meaning.

-   `sublist` – a recursive concatenation enclosed in parentheses.

### Grammar implementation

Grammar rules describing parser are separated into several files (see the figure of all grammar rules in \[parser_rules\]):

-   `hlasm_parser.g4` – Top level rules are stored here.

-   `lookahead_rules.g4` – Rules for lookahead mode.

-   `label_field_rules.g4` – Rules taking care of label field of statement.

-   `instruction_field_rules.g4` – Rules taking care of instruction field of statement.

-   `operand_field_rules.g4` – Rules taking care of operand field of statement.

-   `macro/machine/assembler/ca/model/deferred_operand_rules.g4` – Various operand field rules.

-   `ca/asm_expression_rules.g4` – Rules for expressions.

-   `data_def_rules.g4` – Rules for data definition.

HLASM context tables
--------------------

HLASM context tables (in code referred simply as `hlasm_context`) are composition of tables and stacks that describe the state of the currently processed open-code. This structure is persistent between source files within an open-code. It is created in an analyzer and has the same lifespan.

It is composed of:

-   *Macro & Copy storage* – stores macro and copy definition definitions.

-   *ID storage* – stores symbol identifiers.

-   *Scope stack* – stores nested macro invocations and local variable symbols.

-   *Global variable symbol storage* – stores global variable symbols.

-   *Source stack* – stores nested source files.

-   *Processing stack* – stores stack of processings in a source file.

-   *LSP context* – stores structures for LSP requests.

-   *Ordinary assembly context* – encapsulates structures describing Ordinary assembly.

### Macro definition

HLASM context stores visited macro definitions in the *macro strorage*.

Macro definition is represented by:

-   *Macro identifier*. It identifies the macro.

-   *Calling parameters*. They are assigned real value when the macro is called.

-   *Block of statement*. It represents the body of the macro.

-   *Block of copy nestings*. It is an array with one-to-one relation with block of statements. Each entry is a list of in-file locations that represents how much is the statement nested in COPY calls.

-   *Label storage*. The storage of sequence symbols that occur in the macro definition.

When macro is called, *macro invocation* object is created. It shares the content of a respective macro definition with an exception of calling parameters as they are assigned real value passed with the call. Also, it contains index to the top statement of the invocation.

The macro invocation is stored in the context’s *scope stack*.

### Scope stack

This stack (stack of `code_scope` objects) holds information about the scope of variable symbols (see \[lab06:var_sym\]). The scope changes when macro is visited. The initial scope is the open-code.

The stack elements contain:

-   In-scope variable symbols.

-   In-scope sequence symbols.

-   Pointer to the macro invocation (NULL if in open-code).

-   Branch counter (for ACTR instruction).

### COPY

HLASM context stores visited COPY members in the *copy strorage*.

COPY member definition is much more simple than the macro definition as it does not hold any more semantic information than the sequence of statements (the definition itself).

When copy is visited, copy member invocation is created and pushed in the copy stack of last entry of the *source stack*.

### Source stack and Processing stack

This stacks are responsible for the nests of opened files (source stack) and what they are opened for (processing stack). As the relation of source entry and processing entry is one-to-many, the information is stored in two arrays rather than one.

When statement processor (see \[lab06:sect_proc\]) is changed (e.g. macro or copy definition is processed, lookahead is needed, ...), this information is stored in the processing stack. If a new file is opened during this change then source stack is updated as well.

Source stack contains:

-   *Source file identifier*

-   *Copy stack* – the nest of copy calls active for the source file.

-   *Processed statement location* – data that locates last processed statement in the source file.

Processing stack contains *processing kind*.

The reasoning of organizing this two stacks in such a way is:

1.  Context has enough information to fully reconstruct the statement.

2.  Easy retrieval of the correct copy stack for copy statement provider.

### ID storage

ID storage holds the string identifiers that are used by the open-code. It stores the string and retrieves a pointer. It is guaranteed that if two different strings with the same value are passed to the storage, the resulting pointers are equal.

It simplifies work with IDs and saves space.

### Variable symbols

\[lab06:var_sym\]

In HLASM language, variable symbol is general term for symbols beginning with ampersand. However, they can be separated into several structures that capture a common behavior:

-   *SET symbols* – represent HLASM SET symbols.

-   *System variables* – represent HLASM system variables.

-   *Macro parameters* – represent HLASM macro parameters.

They inherit common abstract ancestor *variable symbol*. SET symbols are further divided into *SETA*, *SETB* and *SETC* symbols. Macro parameters are divided into *keyword* and *positional* parameters (see \[fig06:var\]). They are stored in respective storage (global storage, scope stack, macro definition) that determines their scope.

<img src="img/variable_arch.svg" alt="The inheritance of variable symbols." />

### LSP context

The LSP context serves as the collection point for the data needed to answer the LSP requests. It is a part of the HLASM context to be able to pass on the LSP data between different parsed files.

The LSP data collector stores its values inside the LSP context tables. More about the collection of the data and their values can be found in \[lsp_data\].

### Ordinary assembly context

The above described structures aimed to describe the high-level part of the language (code generation). As we move closer to the resulting object code of the source file, the describing structures get complicated. Therefore, HLASM context contains object storing just this part of the processing.

<img src="img/ord_ctx_arch.svg" alt="The composition of ordinary assembly context" />

Ordinary assembly context consists of three main components (see \[fig06:ord_ctx\]):

1.  *Symbol storage*. Stores ordinary symbols (see \[ord_sym\]).

2.  *Section storage*. Has notion of all generated sections, each section containing its location counters.

3.  *Symbol dependency tables*. Contains yet unresolved dependencies between symbols prior to the currently processed instruction.

#### Symbol

This class represents HLASM ordinary symbol (see \[ord_sym\]). Besides its identifier and location, symbol contains *value* and *attributes* components.

Value  
can be assigned *absolute* or *relocatable* values. With addition to that, it can also be assigned an empty value stating that symbol is not yet defined.

Attributes  
structure holds symbol attributes like type, length, scale and integer.

#### Section

Section is a structure representing HLASM section (created by CSECT, DSECT, ...). It contains enumeration *section kind* describing type of the section prior to the used instruction. The structure also holds *location counter storage* with defined location counters.

#### Location counter

This structure contains data and operations for one location counter. The data is stored in helper sub-structure *location counter data*.

Location counter data  
is a structure defining current value of the location counter. It consists of:

-   *Storage* stating total number of bytes occupied by the location counter.

-   Vector of *spaces*, blocks of bytes with yet not known length.

-   Vector of *storage* between each space.

-   Currently valid *alignment* (used when data contain spaces).

The location counter value is transformable into a relocatable value. It is represented by structure *address*.

Address  
consists of:

-   Array of *bases*. A base is a beginning of a corresponding section. They serve as points of reference for the address.

-   Array of *spaces* that are present in the address.

-   *Offset* from the bases.

The common composition of an address is one base section (as the start of the address) and value of storage (as the offset from it).

The need for the whole array of bases to be present is because addresses from different sections can be arbitrarily added or subtracted. This information is needed as the correct sequence of arithmetic operations can reduce number of bases (even spaces) to zero and create absolute value. This value can be later used in places where a relocatable value would be forbidden.

Space  
is block of bytes with yet not known length. It is created in the active location counter when execution of counter’s operation can not be performed due to non previously defined ordinary symbols. See the different kind of spaces and the reason of creation in the \[tab06:space\].

When a space length becomes known, all addresses containing the spaces need to be updated (remove the space and append offset). Therefore, space structure contains an array of address listeners. Hence, when an address is assigned a relocatable value that contains the space, the address is added to its array. This serves as an easy point of space resolving.

| **Space Kind** |                                                **Creation**|
|:---------------|-----------------------------------------------------------:|
| Ordinary       |             when instruction outputs data of unknown length|
| LOCTR begin    |   when defining more than one location counter in a section|
| Alignment      |    when current alignment is unknown due to previous spaces|
| LOCTR set      |      when moving counter’s value to the address with spaces|
| LOCTR max      |  when moving counter’s value to the next available location|
| LOCTR unknown  |      when moving counter’s value to the yet unknown address|

ORG instruction can arbitrarily move location counter’s value forward and backward. With addition to that, ORG can also order location counter to set it’s value to the next available value (the lowest untouched address, see \[loctr\]). Combining this with the possible spaces creation, location counter holds an array of the location counter data to properly set the next available value.

#### Symbol dependency tables

\[symbol_dependency_tables\]

HLASM forbids cyclic symbol definition. This component maintains dependencies between symbols and detects possible cycles. Let us describe the main components of dependency resolving.

Dependant  
is a structure used in the symbol dependency tables. It encapsulates objects that can be dependent on another. Dependant object can be a *symbol*, *symbol attribute* and *space*.

Dependable  
interface is implemented by a class if its instance can contain dependencies. The interface has a method to retrieve a structure holding the respective *dependants*.

Resolvable  
interface adds up to the dependable interface. It is implemented by objects that serve as values assignable to *depednants*. It provides methods to return *symbol value* with help of the dependency solver.

Dependency solver  
is an interface that can return value of the symbol providing its identifier. It is implemented by Ordinary assembly context.

Having described building blocks, we can move to the symbol dependency tables composition.

Dependency map  
is the primary storage of dependencies. It has *dependants* as keys and *resolvables* as values. The semantics for pair *(D,R)* is that D is dependent on the dependencies from R. Each time new dependency is added, this map is searched for cycle.

Dependency sources map  
serves as a source objects storage of a resolvable in the dependency map. Hence for the pair *(D,R)* from dependency map, source object of *R* is in the dependency source map under the key *D*.

The source objects are statements. To be more specific, as one statement can be a source for more distinct resolvables, this source map only stores pointers to the *postponed statements storage*.

Postponed statements storage  
holds statements that are sources of resolvables in dependency map. The reason they are stored is that they can not be checked yet as they contain dependencies. Therefore, they are postponed in the storage until all of the dependencies are resolved. Then they are passed to the respective checker.