numbers=list(map(int,input("Enter numbers: ").split()))
positive=[]
negative=[]
for i in numbers:
    if i>=0:
        positive.append(i)
    else:
        negative.append(i)
print("Positive:",positive)
print("Negative:",negative)

OUTPUT:
Enter numbers: 10 -5 3 -2 0 8
Positive: [10, 3, 0, 8]
Negative: [-5, -2]
