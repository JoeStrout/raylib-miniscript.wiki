## Matrix

|Name | Parameters | Purpose |
|-----|------------|---------|
|[ofSize](Matrix.ofSize) |**rows**, **columns**, **initialValue**=0 |Create a new matrix of the given size, filled with a number or by calling a function |
|[identity](Matrix.identity) |**size** |Create a new square identity matrix |
|[fromList](Matrix.fromList) |**sourceList** |Create a new matrix from a 1D or 2D list of numbers |
|[fromRawData](Matrix.fromRawData) |**rd**, **dtype**="auto", **startPos**=0, **rows**=null, **columns**=null |Create a new matrix from data in a RawData buffer |
|[toFlatList](Matrix.toFlatList) | |Get all elements as one flat list, row by row |
|[getElem](Matrix.getElem) |**row**, **column** |Get the element at the given row and column |
|[setElem](Matrix.setElem) |**row**, **column**, **value**=0 |Set the element at the given row and column |
|[getRow](Matrix.getRow) |**row** |Get one row as a list of numbers |
|[setRow](Matrix.setRow) |**row**, **values** |Set one row from a list of numbers, or set every element in it to one number |
|[getColumn](Matrix.getColumn) |**column** |Get one column as a list of numbers |
|[setColumn](Matrix.setColumn) |**column**, **values** |Set one column from a list of numbers, or set every element in it to one number |
|[getSub](Matrix.getSub) |**row**=0, **col**=0, **rows**, **columns**, **out** |Copy a rectangular block out into a new matrix (or into out) |
|[setSub](Matrix.setSub) |**row**=0, **col**=0, **m2** |Copy another matrix into this one at the given row and column |
|[reshape](Matrix.reshape) |**rows**, **columns** |Change the shape without moving any elements (this is not a transpose) |
|[resize](Matrix.resize) |**rows**, **columns** |Change the shape, keeping the top-left block and zero-filling any new elements |
|[reserve](Matrix.reserve) |**rows** |Pre-allocate room for the given number of rows, without changing the matrix |
|[trim](Matrix.trim) | |Release any memory reserved beyond the current size |
|[removeRow](Matrix.removeRow) |**index** |Remove a row, moving the rows below it up |
|[removeRowFast](Matrix.removeRowFast) |**index** |Remove a row by moving the last row into its place (changes the row order) |
|[equals](Matrix.equals) |**m2**, **tolerance**=1e-9 |Get whether this matrix matches another matrix or list, within a tolerance |
|[gemm](Matrix.gemm) |**B**, **addend**, **out**, **transA**=0, **transB**=0, **alpha**=1, **beta**=1 |General matrix multiply-add: alpha * self * B + beta * addend, with optional transposes |
|[elemMultiplyBy](Matrix.elemMultiplyBy) |**x** |Multiply each element in place by a number, or elementwise by a matrix or list |
|[elemDivideBy](Matrix.elemDivideBy) |**x** |Divide each element in place by a number, or elementwise by a matrix or list |
|[pow](Matrix.pow) |**k** |Raise each element to a power, in place |
|[abs](Matrix.abs) | |Replace each element with its absolute value |
|[sqrt](Matrix.sqrt) | |Replace each element with its square root |
|[round](Matrix.round) |**places**=0 |Round each element to the given number of decimal places |
|[clamp](Matrix.clamp) |**lo**, **hi** |Limit each element to the range lo to hi (either may be null) |
|[fill](Matrix.fill) |**value**=0 |Set every element to the given value |
|[randomize](Matrix.randomize) |**mean**=0, **sd**=1 |Fill with normally distributed random numbers of the given mean and standard deviation |
|[apply](Matrix.apply) |**func** |Replace each element with the result of func(value) |
|[apply1](Matrix.apply1) |**func**, **arg1** |Replace each element with the result of func(value, arg1) |
|[sum](Matrix.sum) |**axis** |Get the sum of all elements, or of each column (axis 0) or row (axis 1) |
|[sumOfSquares](Matrix.sumOfSquares) |**axis** |Get the sum of the squared elements, overall or per column (axis 0) or row (axis 1) |
|[max](Matrix.max) |**axis** |Get the largest element, overall or per column (axis 0) or row (axis 1) |
|[min](Matrix.min) |**axis** |Get the smallest element, overall or per column (axis 0) or row (axis 1) |
|[argmax](Matrix.argmax) |**axis** |Get the index of the largest element, overall or per column (axis 0) or row (axis 1) |
|[argmin](Matrix.argmin) |**axis** |Get the index of the smallest element, overall or per column (axis 0) or row (axis 1) |
|[determinant](Matrix.determinant) | |Get the determinant of a square matrix |
|[inverse](Matrix.inverse) | |Get the inverse of a square matrix as a new matrix |
|[solve](Matrix.solve) |**b** |Solve self * X = b for X, returning X as a new matrix |
|[swapRows](Matrix.swapRows) |**row1**, **row2** |Swap two rows in place |
|[swapColumns](Matrix.swapColumns) |**column1**, **column2** |Swap two columns in place |
|[rowCross](Matrix.rowCross) |**m2** |Get the cross product of each row with the matching row of m2 (both 3 columns wide) |
|[convolve](Matrix.convolve) |**kernel**, **out** |Apply a kernel (correlation) at every position where it fits, into a same-sized matrix |
|[sigmoid](Matrix.sigmoid) | |Apply the sigmoid function to each element, in place |
|[tanh](Matrix.tanh) | |Apply the tanh function to each element, in place |
|[softmax](Matrix.softmax) |**axis**=1 |Apply softmax in place, across each row by default |
|[greaterThan](Matrix.greaterThan) |**x** |Replace each element with 1 if it is greater than x, or 0 otherwise |
|[softmaxCrossEntropy](Matrix.softmaxCrossEntropy) |**targets**, **outProbs** |Get the per-sample softmax cross-entropy loss of these logits against targets |
|[toRawData](Matrix.toRawData) |**rd**, **dtype**="float64", **startPos**=0, **includeHeader**=1 |Write the matrix into a RawData buffer, returning the position after what was written |
|[readRawData](Matrix.readRawData) |**rd**, **dtype**="auto", **startPos**=0 |Read data from a RawData buffer into this matrix, returning the position after what was read |
|[format](Matrix.format) |**fieldWidth**=10, **precision**, **columnSep**="", **rowSep** |Get the matrix as a human-readable table string |
|[size](Matrix.size) | |Get the shape of the matrix as [rows, columns] |
|[size=](Matrix.size=) |**value** |Set the shape, keeping the top-left block and zero-filling any new elements |
|[rows=](Matrix.rows=) |**value** |Set the number of rows, keeping the top-left block and zero-filling any new elements |
|[columns=](Matrix.columns=) |**value** |Set the number of columns, keeping the top-left block and zero-filling any new elements |
|[capacity](Matrix.capacity) | |Get how many elements the matrix can hold without reallocating |

