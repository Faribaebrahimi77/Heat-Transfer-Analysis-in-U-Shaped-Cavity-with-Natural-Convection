# Heat-Transfer-Analysis-in-U-Shaped-Cavity-with-Natural-Convection
Numerical analysis of heat transfer and fluid flow in a U-shaped cavity investigating natural convection effects, temperature distribution, and heat transfer performance using computational methods.

# Application of the Explicit Method


<img width="717" height="93" alt="image" src="https://github.com/user-attachments/assets/e1d4cc3f-c451-48dd-8a47-54e1f16d8050" />

Using the formula presented above, we first examine the convergence behavior of the solution for this method through simulation in MATLAB. According to the problem requirements, in this section we need to reach a specific time interval that represents the stability limit of the solution. The stability condition for this method is as follows:

​

To verify the above relation, we first fix the spatial intervals and then run the code for different time steps to determine whether the condition holds or not.

The code is presented at the end of the report, but here it is necessary to provide the following explanation regarding the code:

The number of nodes in the longitudinal direction is 64, and in the transverse direction is 32.
<img width="930" height="399" alt="image" src="https://github.com/user-attachments/assets/dc702f24-d9a6-43cb-9bd9-9074e5252c38" />
<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/a20f2d5e-b526-4da0-8d40-4dcbaf28683e" />
<img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/5a5232cb-2897-45ce-8171-08216c608834" />

# Investigation of the Convergence Behavior of the Explicit Method
<img width="996" height="604" alt="image" src="https://github.com/user-attachments/assets/5cda5285-0ab2-4986-a67c-838ff6dc67f3" />
<img width="1023" height="512" alt="image" src="https://github.com/user-attachments/assets/21ab2666-dda5-4cfc-837b-6916b0610f3b" />

# Implicit

<img width="989" height="505" alt="image" src="https://github.com/user-attachments/assets/4230373a-92b3-4bcb-bff6-b734e2b3b309" />
