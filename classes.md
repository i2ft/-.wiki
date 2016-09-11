public -> all access allow 

privated -> accessible only through that interface.
```
class Vector{
public:
	Vector(int s) : elem{new double[s],sz{s}{} // construct a Vector
	double& operator[](int i){return elem[i]; //element access : subscripting
	int size(){return sz;}
private:
	double* elem; //pinter to the elements
	int sz; //the number of elements
};
```
can define a variable of New type Vector:

`Vector v(6) ; // a Cector with 6 elements`

Vector object graphically:
![a](http://i.imgur.com/PQDsFSk.png)


public classs->
```
double read_and_sum(int s)
{
	Vector v(s);
	for(in i=0;i!=v.size();++i)	//make a vector of s elements
		cin>>v[i]		//re into elements

	double sum=0;
	for(int i=0; i!=v.size();++i)
		sum+=v[i];		/take the sum of the elements
	return sum;
}
```

constructor -> used to construct object of a class 

Vector() -> replaces -> vector_init() -> eliminate problem -> uninitialized variables for a class

Vector(int) defines -> objects type of class  -> argumnets int number  -> constructor defines initializes number numers;


`.elem{new doyble[s]},sz{s}`


problem ->not provide  "give back " mechanisim -> solve that Enumerations


	
