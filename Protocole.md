# Request
## Structure

`NEX:version/header_name=header_value;header_value2;/module:: (ou interface:) command;param_name=value1;value2;;binary_data...`  
Les requêtes entrantes et sortantes possèdent le même format.

**Exemple :** client -> server `NEX:1.0/data_size=5;5;/nxs::file_get;name=Fichier;;12345ABCDE`  
server -> client `NEX:1.0/data_size=520;/nxs::response;;data...`  
Les valeurs utilisant le caractère `;` doivent l'échapper par `\;`

## Gestion des requêtes entrantes

La requête entrante est créée depuis le buffer puis validée d'après la commande serveur définie.  
Une requête possède 2 status : **process_complete** et **transfer_complete**  
Ils sont initialisés à la réception de la nouvelle requête  
`Protocol::process_complete(false);`  
`Protocol::transfer_complete(true);`  
Les headers passent ensuite une phase de _preprocess_ puis _process_ puis la requête exécute la commande serveur.  
A chaque réception des données, les headers et la requête sont exécutés tant que le process ou le transfert est actif.

## Commande serveur

On peut ajouter des sets de commande de cette manière :  

    template<>
    void command::initialize<command::file>()
    {
        command& file_add = nxs::command::add("nxs", "file_add", &commands<command::file>::add);
        file_add.wait_transfer(true); // attend le transfert complet avant d'exécuter la commande
        file_add.header_add<headers::data_target>(headers::data_target::hdd); // défini (et écrase) le header data_target
        file_add.param_add("name");

        command& file_get = nxs::command::add("nxs", "file_get", &commands<command::file>::get);
        file_get.param_add("path");
    }
 
# Header
## Créer un header
Voici le header **data_size**

        // data_size
        class NXS_SHARED data_size : public basic_header<std::vector<size_t>>
        {
        private:
            size_t _data_index;
            size_t _data_offset;
        public:
            constexpr static header::code id() { return header::data_size; }
            constexpr static const char* name() { return "data_size"; }

            data_size() : basic_header(id() , name()) {}
            data_size(size_t value) : basic_header(id() , name(), value) { }

            void preprocess(network::protocol&) override;
            void process(network::protocol&) override;
        };
        namespace detail { template<> struct initializer<header::data_size> { using type = headers::data_size; }; }

**data_size** hérite de basic_header<std::vector<size_t>> pour spécifier que le header prend un tableau de size_t en valeur.  
**preprocess** est appelé lorsque lorsque le protocole reçoit la requête  
**process** est appelé à chaque réception de données