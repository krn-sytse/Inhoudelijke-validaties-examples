# NLCS++ Java CLI Validation

This project serves as a very basic example of how NLCS++ validations can be performed using [Saxon-HE](https://github.com/Saxonica/Saxon-HE) in a Java CLI.

## Getting Started

### Installing

1. Run `./install.sh` to install the JARs and latest NLCS++ validation release

### Executing validations

```sh
# Validate the passing NLCS++ sample file
java -jar saxon-he.jar -xsl:dist/v12.1/rules/transpiled_phases/main_scope_checks.xsl -s:../passing.xml -o:../passing_java.svrl.xml

# Failing the failing NLCS++ sample file
java -jar saxon-he.jar -xsl:dist/v12.1/rules/transpiled_phases/main_scope_checks.xsl -s:../failing.xml -o:../failing_java.svrl.xml
```

The NLCS++ validation reports should generate at `passing_java.svrl.xml`/`failing_java.svrl.xml`.