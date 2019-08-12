`#include <iostream>

using namespace std;

class student
{
private:
	char name[25];
	char branch[7];
	int cgpa;
	int sem;

public:
	student()
	{
		cout << "Student Name" << endl;
		cin >> student::name;
		cout << "Branch" << endl;
		cin >> student::branch;
		cout << "Semester" << endl;
		cin >> student::sem;
		student::cgpa = 0;
	}
	void update_cgpa(int cg)
	{
		student::cgpa = cg;
	}
	void change_branch()
	{
		if (sem == 3 || sem == 4)
			cout << "Enter the new branch code";
		cin >> student::branch;
	}
	void update_sem()
	{
		student::sem++;
	}
};

int main()
{
	student s1;
	int cg;
	cout << "Enter the CGPA";
	cin >> cg;
	s1.update_cgpa(cg);
	s1.update_sem();
	s1.change_branch();
}`