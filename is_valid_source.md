# Utility function to verify location

## Description

Utility function to verify location

## Usage

```r
is_valid_source(Source, stopOnError = TRUE)
```

## Arguments

* `Source`: either FromObservation or FromNormals.
* `stopOnError`: stop the script if an error occured

## Value

NULL if valid, error message list otherwise.

## Examples

```r
is_valid_source( "FromObservation" );#valid Source
is_valid_source( "FromSky", FALSE );#invalid Source
```


