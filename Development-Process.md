# Setup
Everything described below is done using the IntelliJ Ultimate Edition and is just a suggestion.\
After importing jconstraints as a Gradle project there should be a main module called jconstraints with several submodules (e.g. jconstraints-core). You need to create another module which you can name as you like.\
Next you need to get the dependencies right. Add them when you need them. Depending on the rest of your setup everything could work without any special precautions necessary. If it does not work right away, here are a few tips on how to get it to work:\
\
Missing dependencies could be found under\
```~/.m2/repository/```\
or\
```~/.gradle/caches/modules-2/files-2.1/```\
You can add the jars as a dependency.\
Others may be e.g. the commons-math for z3. This one and a few others, if not findable in the already through Gradle downloaded dependencies, can be found on the internet. (E.g [commons-math](http://commons.apache.org/proper/commons-math/download_math.cgi))

Sometimes you also have to add the submodules you want to use as dependencies.

If you have problems building the project, it could help setting a module specific compile output path. Go to\
```Project Structure -> Project Settings -> Modules -> Your Module -> Paths```\
and tick the bullet *Use module compile output path* and set the output path.

It can also be usefull to add the main repository to git, so you can for example pull from it. This can be done using\
`git remote add upstream https://github.com/tudo-aqua/jconstraints.git`.

# Using jconstraints
The easiest way to test the functionality of your changes is to write short programs which make use of them. To use them it is first of all often needed to solve some constraints:
## Solving Constraints
Solving constraints will be shown with the example of SMT-LIB problems. SMT-LIB problems can easily be processed.
1. First you can define a String containing your smt program.
2. This String can then be parsed into a [`SMTProblem`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/smtlibUtility/SMTProblem.java) using the [`SMTLIBParser`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/smtlibUtility/parser/SMTLIBParser.java).
3. Afterwards it needs to be converted to an [`Expression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java).
4. Then you have to create a [`ConstraintSolver`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/ConstraintSolver.java) to solve the problem. This can be done using the [`ConstraintSolverFactory`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/solvers/ConstraintSolverFactory.java). This class provides useful methods such as:
  * `getNames()` provides a `Set` containing all found solvers that can be used
  * `createSolver("solvername")` creates an object of the specified solver
5. To save the solution you need a [`Valuation`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Valuation.java).
6. This [`Valuation`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Valuation.java) then must be given to the solve method. Additionally it needs the [`Expression`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/api/Expression.java) that should be solved. The solver then saves a possible solution to the problem in the Valuation object.
7. This solution can be used as needed. For example you can view it if you print it.
```
1. | String easysmt = "(declare-const a Int)\n" +
   |                  "(declare-const b Int)\n" +
   |                  "(assert (> a 10))\n" +
   |     	      "(assert (< b 20))\n" +
   |    	      "(assert (< a b))";
2. | SMTProblem smtProb = SMTLIBParser.parseSMTProgram(easysmt);
3. | Expression<Boolean> expr = smtProb.getAllAssertionsAsConjunction();
4. | ConstraintSolver solver = ConstraintSolverFactory.createSolver("z3");
5. | Valuation val = new Valuation();
6. | solver.solve(expr, val);
7. | System.out.println("Val: "  + val);
--------------------------------------------------------------------------
Output:
Val: a:=11,b:=12
```

Some other non-smt-problems can also parsed using [`ParserUtil`](../tree/develop/jconstraints-core/src/main/java/gov/nasa/jpf/constraints/parser/ParserUtil.java).

# Commit Procedure
First you have to make sure you use Java 11 as your current java version. Normally jconstaints needs to be run using Java 8, so you need to change the version. If you have both versions installed this can easily be done using\
`sudo update-alternatives --config java`. For the following steps you have to be in jconstraints root folder. You can also use `./gradlew tasks` to show all available tasks.
After that the procedure is as follows:
1. Test your changes: Tests can be run automatically using `./gradlew test`.
2. Add the license headers: Run `./gradlew updateLicenses`.
3. Format the code: Run `./gradlew googleJavaFormat`.
4. Commit you changes using git. Normally `git commit -S .` is enough, but there can be exceptions. You should use the `-S` option to sign your commits using gpg, but you have to set it up first.
5. Rebase your code: If you have done multiple commits you should rebase them and squash them together first to achieve a clean commit history. To do that you can run `git rebase -i HEAD~N` where N is the number of commits you want to squash into the Head. You will then get a list of all affected commits. You then change `pick` from all but the first commit so `s` and after that you can change the commit message of the squashed commit. Then you have to sign the squashed commit again. You can do this by running `git commit --amend -S`.
6. Push your commit: Run `git push origin` or `git push origin --force` if you rebased.
7. Now you can create a pull request to the main repository.
After all that you may want to change the java version back to 8 if you want to run jconstraints thorugh the console.