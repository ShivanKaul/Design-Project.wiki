## Multinomial vs binary

For now, the main goal of our project will be answering the following session: given a biometric-recording session, can we predict whether the session was an EXERCISE session or an EMOTION session?

Our data is for EMOTION is finer-grained - we have FEAR, HAPPINESS, etc. For now though, those are being grouped together; our problem is one of binary classification. Afterwards, when we want to be able to distinguish between these emotions we will use multinomial regression using OvR.