Different coders come with different background. Readability of code is much improved, if common ground is set. Coding according to common standards eases presentation of the code outside the group / department.

The specifics were discussed. Further changes are possible. 
## **Notation**
Use the snake notation in names -- separate the words with underscores.

*Example:*     

`lower_case_with_underscores <- function(x)`

## **Line length**
The maximum line length should go under 80 characters always, where is it possible and reasonable. There is a guide in RStudio IDE for that.     Go to:     *Options* > *Code* > *Display* > *Show margin(80)*.

## Spacing
Always place space after comma.


Place spaces around all binary operators =, <, >, !=, etc.     
*example:*        
`x > y`     
`(x || y) > z`     

## Assignment operators
Assignment op. have to always be surrounded with empty spaces.     
*example:*      
`const_x <- 5.451`

## Indentation
Indent with two spaces. A tab could be a different number of columns depending on your environment, but a space is always one column.    

## Braces
### Curly braces    
Opening curly brace should never go on its own line. The closing one always should.    
*example:*      
```
for (i in 1:20) {      
  a[i] <- b      
}
```
### Lonely else
Always surround else with braces.     
*example:*      
```
if (condition) {
...
} else {
...
}
```

## Documentation
### Comments
Use comments wherever the code chunk is not understandable on first sight.
When creating new function, next first line should give a comprehensive.       
*example:*        
```
# Create histogram of frequency of campaigns.
hist(df$pct.spent,
  breaks = "scott",  # method for ...
  main   = "Histogram: fraction budget spent",
  xlab   = "Fraction of budget spent",
  ylab   = "Frequency (count of campaignids)")
```
### Function documentation
Try to describe function purpose and properties in the defintion.     
*example:*      
```
dot_product <- function(x, y, ) {
# Computes dot product of two vector inputs.
# Args:
#  x: Transposed numerical vector.
#  y: Simple numerical vector.
# Returns:
#  Dot product of both x, y.
  
  x %*% y 
}	
```

## TODO's
In general, do not use them since the [Issues](https://github.com/KVHEM/drought_uncertainty/issues) feature on GitHub is much more capable.     



