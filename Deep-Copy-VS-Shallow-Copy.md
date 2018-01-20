**What Is Cloning?**

**Cloning** is a process of creating an exact copy of an existing object in the memory. In java, clone() method of java.lang.Object class is used for cloning process. This method creates an exact copy of an object on which it is called through **field-by-field** assignment and returns the reference of that object. Not all the objects in java are eligible for cloning process. The objects which implement Cloneable interface are only eligible for cloning process. Cloneable interface is a marker interface which is used to provide the marker to cloning process. Click here to see more info on clone() method in java.

Both shallow copy and deep copy are related to this cloning process. The default version of clone() method creates the shallow copy of an object. To create the deep copy of an object, you have to override the clone() method. Let’s see how these shallow copy and deep copy work.


Class Course

{

	String subject1;

	String subject2;

	String subject3;

	public Course(String sub1, String sub2, String sub3)
	{
		this.subject1 = sub1;

		this.subject2 = sub2;

		this.subject3 = sub3;
	}
}

class Student implements Cloneable
{
	int id;

	String name;

	Course course;

	public Student(int id, String name, Course course)
	{
		this.id = id;

		this.name = name;

		this.course = course;
	}

	//Default version of clone() method. It creates shallow copy of an object.

	protected Object clone() throws CloneNotSupportedException
	{
		return super.clone();
	}
}

public class ShallowCopyInJava
{
	public static void main(String[] args)
	{
		Course science = new Course("Physics", "Chemistry", "Biology");

		Student student1 = new Student(111, "John", science);

		Student student2 = null;

		try
		{
			//Creating a clone of student1 and assigning it to student2

			student2 = (Student) student1.clone();
		}
		catch (CloneNotSupportedException e)
		{
			e.printStackTrace();
		}

		//Printing the subject3 of 'student1'

		System.out.println(student1.course.subject3);         //Output : Biology

		//Changing the subject3 of 'student2'

		student2.course.subject3 = "Maths";

		//This change will be reflected in original student 'student1'

		System.out.println(student1.course.subject3);       //Output : Maths
	}
}
