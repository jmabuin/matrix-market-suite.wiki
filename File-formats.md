# Matrix Market

Of course, Matrix Market Suite works with the Matrix Market format. In this format, elements from a matrix are represented in a coordinate way inside a file. For example:

    %%MatrixMarket matrix coordinate real general
    2 2 4
    1 1 0.0085241
    1 2 0.00267263
    2 1 0.00180692
    2 2 0.00149404

Here we can see a first line with the matrix information. In this case is a general coordinate matrix with real values. In the second line, the information about the matrix dimensions appear. In this case, 2 rows, 2 columns and 4 nnz (number of non zero elements).

In the case of symmetric matrices, only the lower diagonal information is provided, as the upper diagonal is the same but transposed. For example.

    %%MatrixMarket matrix coordinate real symmetric
    2 2 4
    1 1 0.008524
    2 1 0.002673
    2 2 0.001807

# Row Per Line
In some occasions, it could be helpful to have a whole matrix row into one file line. This is hat we called the *Row Per Line* format. An example:

    %%MatrixMarket matrix array real general
    3 3 9
    0:0.00036023,0.00049013,0.00912709,
    1:0.00407382,0.00444087,0.00081668,
    2:0.00823754,0.00648432,0.00820607,

As in the Matrix Market format, a header with the type of matrix is used. Also, in the second line the matrix dimensions appear. From here, each line is a matrix row. The first item is the row number. This row number is separated from the row values by a ":" character. After this character the values are stored. The row values are separated by a "," character.