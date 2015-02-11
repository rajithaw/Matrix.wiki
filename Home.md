####Project Description
A general purpose matrix class which can be used for easily performing matrix manupilation functions like Multiplication, Division, Addition, Substraction and finding Inverse, Determinant, Transpose etc.

####Usage

**_Construction_**

    Matrix result = new Matrix(3, 3);

**_Equality_**

    bool result = matrix1 == matrix2;

**_Inequality_**

    bool result = matrix1 != matrix2;

**_Addition_**

    Matrix result = matrix1 + matrix2;

**_Substraction_**

    Matrix result = matrix1 - matrix2;

**_Multiplication_**

    Matrix result1 = matrix1 * matrix2;
    Matrix result2 = matrix1 * 3;

**_Division_**

    Matrix result = matrix1 / 3;

**_Transpose_**

    Matrix result = ~matrix1;

**_Inverse_**

    Matrix result = !matrix1;

**_Power_**

    Matrix result = matrix1 ^ 3;

**_Determinant_**

    float det = matrix1.Determinant();

**_Adjoint_**

    Matrix adj = matrix1.Adjoint();

**_Minor_**

    Matrix min = matrix1.Minor(1, 1);