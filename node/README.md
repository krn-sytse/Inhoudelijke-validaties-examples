# NLCS++ SaxonJS Validation

This project serves as a very basic example of how NLCS++ validations can be performed using [saxonjs-he](https://www.npmjs.com/package/saxonjs-he) in Node.js.

## Getting Started

### Installing

1. Run `npm install` to install the required modules and latest NLCS++ validation release
2. Run `npm run transpile` and install the [xslt3-he](https://www.npmjs.com/package/xslt3-he) package when prompted

### Executing validations

```sh
# Validate the passing NLCS++ sample file
npm run validate -- xml=../passing.xml

# Failing the failing NLCS++ sample file
npm run validate -- xml=../failing.xml
```

The NLCS++ validation reports should generate at `passing_node.svrl.xml`/`failing_node.svrl.xml`.