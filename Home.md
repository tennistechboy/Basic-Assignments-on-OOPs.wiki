`Welcome to the Basic-Assignments-on-OOPs wiki!

`#include <iostream>

using namespace std;

int curr_num = 1000;
int asg_num()
{
	return curr_num++;
}

class date
{
	int day;
	int month;
	int year;

public:
	date()
	{
		int flag = 1;
		int day, month, year;
		cout << "Enter the date of birth\n";
		while (flag)
		{
			cout << "Enter the Year in YYYY format\n";
			cin >> year;
			break;
		}
		//Code to check wether the year entered leap year.
		int leap = 0;
		if (year % 4 == 0)
		{
			if (year % 100 == 0)
			{
				if (year % 400 == 0)
					leap = 1;
				else
					leap = 0;
			}
			else
				leap = 1;
		}
		else
			leap = 0;

		while (flag)
		{
			cout << "Enter the Month in MM format\n";
			cin >> month;
			if (month > 0 && month < 13)
				break;
			cout << "Entered date is invalid\n";
		}
		while (flag)
		{
			cout << "Enter the Date in DD format\n";
			cin >> day;
			if (leap && month == 02 && (day > 0 && day <= 29))
				break;
			else if (month == 02 && (day > 0 && day <= 28))
				break;
			else if (month != 02 && day > 0 && day <= 31)
				break;
			cout << "Entered date is invalid\n";
		}
		date::day = day;
		date::month = month;
		date::year = year;
	}
	date(int dd,int mm,int yyyy)
	{
		date::day = dd;
		date::month = mm;
		date::year = yyyy;
	}
};

class employee
{
private:
	int number;
	int rank;
	int salary;`

public:
	employee()
	{
		cout << "In the useless const";
		int rank, sal;
		cout << "Enter the employ rank of e1";
		cin >> rank;
		cout << "Enter the new salary";
		cin >> sal;
		number = asg_num();
		rank = rank;
		salary = sal;
		date DoB;
	}

	employee(employee& emp) {};

	employee(int rank, int salary)
	{
		number = asg_num();
		employee::rank = rank;
		employee::salary = salary;
		cout << "Const with r and s";
		date DoB;
		cout << "Still here";
	}

	void num_update(int new_number)
	{
		number = new_number;
	}

	date DoB_update()
	{
		cout << "Update section";
		//Updates the date of birth, it is stored in DD-MM_YY format
		int flag = 1;
		int day, month, year;
		cout << "Enter the date of birth\n";
		while (flag)
		{
			cout << "Enter the Year in YYYY format\n";
			cin >> year;
			break;
		}
		//Code to check wether the year entered leap year.
		int leap = 0;
		if (year % 4 == 0)
		{
			if (year % 100 == 0)
			{
				if (year % 400 == 0)
					leap = 1;
				else
					leap = 0;
			}
			else
				leap = 1;
		}
		else
			leap = 0;

		while (flag)
		{
			cout << "Enter the Month in MM format\n";
			cin >> month;
			if (month > 0 && month < 13)
				break;
			cout << "Entered date is invalid\n";
		}
		while (flag)
		{
			cout << "Enter the Date in DD format\n";
			cin >> day;
			if (leap && month == 02 && (day > 0 && day <= 29))
				break;
			else if (month == 02 && (day > 0 && day <= 28))
				break;
			else if (month != 02 && day > 0 && day <= 31)
				break;
			cout << "Entered date is invalid\n";
		}
	
	}

	void rank_increment()
	{
		//Increments rank by one and increases the salary by 1
		rank++;
		salary += 0.25 * salary;
	}
	void update_salary(int new_salary)
	{
		//Assigns a new value to salary
		salary = new_salary;
	}
};

int main(void)
{
	employee e1;
	e1.rank_increment();
	return 0;
}`
