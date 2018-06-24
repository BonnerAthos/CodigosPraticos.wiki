Utilizando a classe Path, Paths e Files dos pacotes java.nio.file.Files, java.nio.file.Path e java.nio.file.Paths para ler o conteúdo de arquivos de forma simples.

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