# pokemon
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Pokedex Simples</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background: #f4f4f9; padding: 20px; }
        .card { background: white; border-radius: 8px; padding: 20px; display: inline-block; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        img { width: 150px; height: 150px; }
    </style>
</head>
<body>
    <h1>Pokedex</h1>
    <input type="text" id="pokemonInput" placeholder="Digite o nome do Pokémon (ex: pikachu)">
    <button onclick="buscarPokemon()">Buscar</button>
    
    <div id="resultado" style="margin-top: 20px;"></div>

    <script>
        async function buscarPokemon() {
            const nome = document.getElementById('pokemonInput').value.toLowerCase();
            const resultadoDiv = document.getElementById('resultado');
            
            try {
                const resposta = await fetch("https://pokeapi.co/api/v2/pokemon/${nome}");
                if (!resposta.ok) throw new Error('Pokémon não encontrado');
                
                const dados = await resposta.json();
                resultadoDiv.innerHTML = `
                    <div class="card">
                        <h2>${dados.name.toUpperCase()}</h2>
                        <img src="${dados.sprites.front_default}" alt="${dados.name}">
                        <p>Tipo: ${dados.types.map(t => t.type.name).join(', ')}</p>
                    </div>
                `;
            } catch (error) {
                resultadoDiv.innerHTML = <p style="color: red;">${error.message}</p>;
            }
        }
    </script>
</body>
</html>
