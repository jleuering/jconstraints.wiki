# Modules
JConstraints consists of 6 modules:
## jconstraints-core
jconstraints-core contains the main functionality of jconstraints like expressions and parsers.

First of all, for all these classes viewing the type hierarchy is very helpful. In IntelliJ you can view this by selecting a class you want to see the subclasses of (e.g. [`Type`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java) or [`Expression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java)) then, from the main menu, select **Navigate | Type Hierarchy** or just press `Ctrl+H?`.\
jconstraints-expressions consist of 3 types of components:
* [`Types`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java)
* [`ExpressionOperators`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/ExpressionOperator.java)
* [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java)

### Types
[`Types`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java) are the jconstraints-specific declaration of types to use in [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java). The types can be found in the\
[`jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/)
package. The java types for example are all implemented and listed in the [`BuiltinTypes`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/BuiltinTypes.java), but they in turn extend other [`Types`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java) (e.g. `SInt32Type` extends [`ConcreteBVIntegerType<Integer>`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/ConcreteBVIntegerType.java)).

### ExpressionOperators
[`ExpressionOperator`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/ExpressionOperator.java) is subclassed by all kinds of operators and comparators for building [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java).\
For example there are [`NumericOperators`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/NumericOperator.java) like `+` and `-`, or [`NumericComparators`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/NumericComparator.java) like `==` and `<`.

### Expressions
[`Expression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) is the top-level type of Expression. It is extended by a lot, more specific, subclasses. These subclasses are scattered across multiple packages, so viewing the class hierarchy is advised. 3 examples of important [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) are:
* [`Variable`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Variable.java) represents the variables in an expression which have a [`Type`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java) and a name.
  * e.g. `Variable.create(SINT32, "_int0");`
* [`Constants`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/Constant.java) represent constants like `1` and `true`. They have a [`Type`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/types/Type.java) and a value.
  * e.g. `Constant.create(SINT32, 100);`
* [`NumericBooleanExpression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/NumericBooleanExpression.java) represents comparisons between numerals which can be answered with a boolean.
  * e.g. 
```
// 120 > 100
NumericBooleanExpression.create(
  Constant.create(SINT32, 120),
  NumericComparator.GE,
  Constant.create(SINT32, 100)
);
```
Most [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) (except for example [`Constants`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/Constant.java)) are defined using [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) itself. For example the [`NumericBooleanExpression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/expressions/NumericBooleanExpression.java) is defined as:
```
public static NumericBooleanExpression create(
    Expression<?> left, NumericComparator operator, Expression<?> right)
```
thus the above example can also include for example a [`NumericCompound`](../tree/develop/jetbrains://idea/navigate/reference?project=jconstraints&path=gov/nasa/jpf/constraints/expressions/NumericCompound.java):
```
// (100 + 20) > 100
NumericBooleanExpression.create(
  NumericCompound.create(
    Constant.create(SINT32, 100),
    NumericOperator.PLUS,
    Constant.create(SINT32, 20)
  ),
  NumericComparator.GE,
  Constant.create(SINT32, 100)
);
```
This recursive definition also works the other way around. For example you can access the nested [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) using:
```
expression.getChildren();
```
Because all of these are [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) you can also define a variable as just `Expression expr;` but then declaring the resulting type is preferred: `Expression<Boolean> expr;`.

You can find more examples of creating [`Expressions`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) of different types in the\
[`jconstraints-benchmarktest/src/main/java/tools/aqua/jconstraints/benchmarktest/benchmarks/`](../tree/develop/jconstraints-benchmarktest/src/main/java/tools/aqua/jconstraints/benchmarktest/benchmarks/) package.

## jconstraints-cvc4
jconstraints-cvc4 contains solver bindings for cvc4 and provides the [`CVC4Solver`](../tree/develop/jconstraints-cvc4/src/main/java/io/github/tudoaqua/jconstraints/cvc4/CVC4Solver.java) and a commandline version of it ([`CVC4SMTCMDSolver`](../tree/develop/jconstraints-cvc4/src/main/java/io/github/tudoaqua/jconstraints/cvc4/CVC4SMTCMDSolver.java)) to be used by jconstraints-core.\
jconstraints-cvc4 does not provide a CVC4Benchmark as the cvc4 java binding does not work correctly for all data types.
## jconstraints-z3
jconstraints-cvc4 contains solver bindings for cvc4 and provides the [`NativeZ3Solver`](../tree/develop/jconstraints-z3/src/main/java/gov/nasa/jpf/constraints/solvers/nativez3/NativeZ3Solver.java) to be used by jconstraints-core.\
jconstraints-z3 also provides a [`Z3Benchmark`](../tree/develop/jconstraints-z3/src/test/java/tools/aqua/jconstraints/benchmarktest/Z3Benchmark.java), using the [[jconstraints-benchmarktest|Structure#jconstraints-benchmarktest]]-module to benchmark this binding's correctnes.
## jconstraints-benchmarktest
jconstraints-benchmarktest contains a collection of [`TestCases`](../tree/develop/jconstraints-benchmarktest/src/main/java/tools/aqua/jconstraints/benchmarktest/benchmarks/TestCase.java), which can be used by the solverbindings, targeting their overall correct processing of expressions instead of single classes.\
All available tests can be found in the\
[`jconstraints-benchmarktest/src/main/java/tools/aqua/jconstraints/benchmarktest/benchmarks/`](../tree/develop/jconstraints-benchmarktest/src/main/java/tools/aqua/jconstraints/benchmarktest/benchmarks/)-package.
## jconstraints-metasolver
TODO
## jconstraints-runner
TODO


# Solver integration
The solver integration is done via the [`SolvingService`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/solvers/SolvingService.java). For a solver to be recognized and usable there needs to be a [`ConstraintSolverProvider`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/solvers/ConstraintSolverProvider.java) for every solver. This Provider needs to be referenced in a File called 
```
gov.nasa.jpf.constraints.solvers.ConstraintSolverProvider
```
This file needs to be located in 
```
src/main/resources/META-INF/services
```
 in the module that contains the solver. (e.g. see [Z3 service](../tree/develop/jconstraints-core/src/main/resources/META-INF/services/gov.nasa.jpf.constraints.solvers.ConstraintSolverProvider)).

However this works only if the built jar file is used. If you want to use a solver directly from their source, e.g. you add them as a dependency in an IDE you need to temporarily copy the META-INF Folder into the root directory of the module for the IDE to recognize it.
