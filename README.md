# c++ projects and codes
1.Mini Calculator using c++


#include <iostream>
using namespace std;
int main(){
    int num1,num2;
    char operation;
    cout<<"enter the number 1"<<endl;
    cin>>num1;
    cout<<"enter the number 2"<<endl;
    cin>>num2;
    cout<<"enter the num2"<<endl;
    cout<<"enter the operation"<<endl;
    cin>> operation;
    switch(operation){
        case '+':cout<<"addition is"<<num1+num2<<endl;
        break;
        case '-':cout<<"subtraction is"<<num1-num2<<endl;
        break;
        case '*':cout<<"multiplication is"<<num1*num2<<endl;
        break;
        case '/':
        if (num2!=0){
            cout<<"dividion is"<<num1/num2<<endl;
        }
        else{
            cout<<"error"<<endl;
        }
        break;
        case '%':cout<<"modlus is"<<num1%num2<<endl;
        break;

        default:cout<<"need to be updated"<<endl;
        break;
         


    }
    return 0;

}
