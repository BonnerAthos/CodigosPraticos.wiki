Utilizando a classe Path, Paths e Files dos pacotes java.nio.file.Files, java.nio.file.Path e java.nio.file.Paths para ler o conteúdo de  arquivos de forma simples.


 `public static void main(String[] args) {`
 		`File caminhoArquivos = new File("C:\\conteudo.txt");`
 		
 		//Getting the file in path pass in parameter
 		`Path path = Paths.get(caminhoArquivos.getAbsolutePath());`
 		`try {`
 		        //Listing all the bytes of file
 			`byte[] bs = Files.readAllBytes(path);`
                        //Getting the list with the rows of file
 			`List<String> strings = Files.readAllLines(path);`
 			//Printing the rows of file
 			`System.out.println("Linhas: " + new String(bs));`
 			`System.out.println("Linhas: " + strings);`
 			
 		`} catch (IOException e) {`
 			`e.printStackTrace();`
 		`}`
	`}`



