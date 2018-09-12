# Utilizando a classe Path, Paths e Files dos pacotes java.nio.file.Files, java.nio.file.Path e java.nio.file.Paths para escrever e ler o conteúdo de arquivos de forma simples.

# Criando e escrevendo em um arquivo 

		File caminhoArquivos = new File("C:\\criandoUmArquivoEEscrevendo.txt");
		//Getting the file in path pass in parameter
		
		Path path = Paths.get(caminhoArquivos.getAbsolutePath());
		//Content for write in file
		String conteudo = "Escrendo dentro do arquivo.";
		//List all the bytes of file
		byte[] bytesDoConteudo = conteudo.getBytes();
		
		try {
			//Writing in the file 
			Path escrevendoNoArquivo = Files.write(path, bytesDoConteudo);
			
			System.out.println("Conteúdo do arquivo escrito : " + new String(Files.readAllBytes(escrevendoNoArquivo)));
			
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}




# Lendo conteúdo de arquivos 

1. >  public static void main(String[] args) { 
1. >          File caminhoArquivos = new File("C:\\conteudo.txt");
1. >   	//Getting the file in path pass in parameter
1. >   	Path path = Paths.get(caminhoArquivos.getAbsolutePath());
1. >   	try {
1. >   	        //Listing all the bytes of file
1. >   		byte[] bs = Files.readAllBytes(path);
1. >                  //Getting the list with the rows of file
1. >   		List<String> strings = Files.readAllLines(path);
1. >   		//Printing the rows of file
1. >   		System.out.println("Linhas: " + new String(bs));
1. >   		System.out.println("Linhas: " + strings);
1. >  		
1. >  	} catch (IOException e) {
1. >  		e.printStackTrace();
1. >  	}
1. >  }

---------------------------------

<jsp:include page="caminho do jsp">


