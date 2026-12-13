# exerc-cios-poo em js

lista de exercícios de poo em js
1/sistema de termómetro
class Termometro{
  constructor(temperatura){
    this.temperatura = 20
  }
  aquecer(valor){
    if(valor<=0 || Number.isNaN(Number(valor))){
     
      return 'valores inválidos'
    }else{
      this.temperatura = this.temperatura+valor
      
      if(this.temperatura < -50){
        tihs.temperatura = -50

      }else if(this.temperatura > 150){
        this.temperatura = 150
    
      }
    }
return this.temperatura
  }

 esfriar(valor){
    if(valor<=0 || Number.isNaN(Number(valor))){
      
      return 'valores inválidos'
    }else{
      this.temperatura = this.temperatura-valor
       
      if(this.temperatura < -50){
        this.temperatura = -50
 
      }else if(this.temperatura > 150){
        this.temperatura = 150

      }
    }
 return this.temperatura




2/sistema de elevador
class Elevador{
  constructor(andaratual,maximo){
    this.andaratual = 0
    this.maximo = 23
  }
  subir(valor){
    if(valor<=0 || valor%1 != 0 || Number.isNaN(Number(valor)) || valor >23){
      return 'valor inválido'
    }else{
      this.andaratual = this.andaratual+valor

        return this.andaratual
      
    }
  }

    descer(valor){
    if(valor<=0 || valor%1 != 0 || Number.isNaN(Number(valor)) || valor >23){
      return 'valor inválido'
    }else{
      this.andaratual = this.andaratual-valor
        return this.andaratual
      
    }
  }
}


3/sistema de estoque
class Estoque{
  constructor(produtos){
    this.produtos = []
  }
  adicionar(produto){
    this.produtos[this.produtos.length] = produto
  }
  buscar(nome){
    let achado = false
    let indice = -1
    for(let i =0;i<this.produtos.length;i++){
      if(this.produtos[i].nome == nome){
        achado = true
        indice = i
      }
    }
    if(achado){
      console.log(this.produtos[i])
      return
    }else{
      return 'item não achado'
    }
  }

  valortotal(){
    let total = 0
    for(let y=0;y<this.produtos.length;y++){
        total += this.produtos[y].preco *this.produtos[y].quantidade
    }
    return total
  }

  produtosbaixos(limite){
    let itensabaixo = []
    let j =0
    for(let x =0;x<this.produtos.length;x++){
      if(this.produtos[x].preco<=limite){
        itensabaixo[j] = this.produtos[x]
        j++
      }
    }
    console.log(itensabaixo)
  }
}
class Produtos{
  constructor(nome,preco,quantidade){
    this.nome = nome
    this.preco = preco
    this.quantidade= quantidade
  }
  
}
  }
   
}
