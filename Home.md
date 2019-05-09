Welcome to the ImagePooling wiki!
# Different type of pooling methods
### 1. Max Pooling 👍 
In max pooling we picking up the max number from the Pooling box in this case it will be 4 * 4 pixels matrix,forexample we are picking up the value 163 from 1 channle.
![Max Poolling](https://github.com/shalayiding/ImagePooling/blob/master/wiki%20source/max_explian.PNG)

    def Matrix_Max(R_matrix, G_matrix, B_matrix):
        RGB_matrix = [0, 0, 0]
        RGB_matrix[0] = max(R_matrix[0])
        RGB_matrix[1] = max(G_matrix[0])
        RGB_matrix[2] = max(B_matrix[0])

        for value in R_matrix:
            if max(value) >  RGB_matrix[0]:
                RGB_matrix[0] =max(value)

        for value in G_matrix:
            if max(value) > RGB_matrix[1]:
                RGB_matrix[1] = max(value)

        for value in B_matrix:
            if max(value)>RGB_matrix[2]:
                RGB_matrix[2] = max(value)

        return RGB_matrix

Result : 
![Max Pooling Result](https://github.com/shalayiding/ImagePooling/blob/master/max_value.png)
![Orginal Image](https://github.com/shalayiding/ImagePooling/blob/master/Lenna_test.png)
