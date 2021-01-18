https://www.tutorialspoint.com/java/java_files_io.htm

https://www.journaldev.com/17794/java-files-nio-files-class

	public static void main(String[] args) throws IOException {
		
/*		File file = new File("Test.txt");

		if(file.exists()) {

			System.out.println("File Already exist ");

		} else {

			file.createNewFile();

			System.out.println("Created");

		}
*/
/* FileReader and File Writer example  
  
 *File file = new File("Test.txt");
		FileWriter fileWriter = new FileWriter(file);

		if(file.exists()) {

			fileWriter.write("Welcome");

			fileWriter.close();

		} else {

			file.createNewFile();

			System.out.println("Created");

		}
		
		FileReader fileReader = new FileReader(file);

		int i = 0;

		while((i=fileReader.read())!=-1) {

			System.out.print((char)i);

		}

		*/
		
		 File file = new File("Test.txt");
		 OutputStream outputStream = new FileOutputStream(file);
		 OutputStreamWriter writer = new OutputStreamWriter(outputStream);
		 writer.append("Vijay");
		 writer.close();
		 //File file = new File("Test.txt");
		 InputStream inputStream = new FileInputStream(file);
		 int i =0;
		 while((i=inputStream.read())!=-1) {
			 System.out.print((char)i);
		 }
		 inputStream.close();

	} 


Interview : https://www.java67.com/2020/02/40-java-io-and-files-interview-questions-answers.html


