![Intellisense.excalidraw](Intellisense.excalidraw.png)

# Bash activation
* uruchamia deamona
* binduje klawisze(bind -x odpala przy naciśnięciu klawisza, $READLINE_LINE zawiera wpisany tekst, $READLINE_POINT zawiera offset kursora)
* co naciśnięcie zbiera kontekst i wysyła do daemona
# Daemon
* działa jako osobny proces z którym komunikuje się za pomocą socketów
* przekazuje kontekst do orchestratora
* ma dostęp do pliku historii
# Tokenizer
* tokenizuje input, dzieli na osobne komendy i wyciąga informacje jaką komendą się teraz zajmujemy(np. żeby dobrać do niej flagi)
# Orchestrator
* zbiera sugestie od różnych prowiderów w jedną listę i przekazuje ją do Engine
* Zbiera je przez jakiś krótki czas, a następnie dodaje te dłuższe jak się skończą(np. LLM, albo nawet LSP).
* Każdy request będzie mieć id, jeżeli engine dostanie te same id to je doda do listy, jeżeli daemon dostanie nowy request to wszystkie niedokończone requesty są cancelowane
# Engine
* mając listę wszystkich sugestii konstruuje ostateczną wersję.
* jeżeli jakiś prowider będzie dłuższy od czasu oczekiwania, to zostanie on dodany później, dlatego engine przechowuje poprzednią listę.
# Renderer
* Wyświetla propozycje w terminalu
# Completion Providers
* Implementują trait autocomplete(context)->Vec<suggestions\>, cancel()
* Możemy pozwolić na customizację prowiderów w jakimś pliku konfiguracyjnym (klucze api itd.)
## Przykłady
* LSP - Language serve protocol, sprawdza poprawność basha
* LLM - wiadomo
* File system - podpowiada nazwy plików, ścieżki
* Man pages - podpowiada flagi, (pokazuje opis?)
* compgen - polecenie bashowe generujące podpowiedzi
* Historia - podpowiedzi na podstawie historii komend
# Context Providers
*  Zbierają i cachują context globalny(np. bash_history, $PATH, Man Pages)
* Wykonują raz na początku, a potem updatują.
# Ważne, ogólne formaty danych
## Sugestia
```rust
struct Suggestion{
	text,
	description,
	mouse_end_index, //wydaje mi sie, ze to moze byc przydatne, aby nie zawsze miec kursor na koncu sugestii
}
```
## Context
wykorzystywany przez wszystkich suggestion providerow
```rust
struct Context{
	// context zebrany podczas wysylania żądania
	tokens,
	active_token_id, //token na ktorym znajduje sie cursor
	pwd,
	// context providers w option
	recent_history,
	man pages,
	paths,
}
```
## Komunikacja terminal -> daemon
Wydaje mi się, że najsensowniej albo pójść po prostu w jsona, albo ewentualnie w serializację do bitów. Tak czy siak wysylalibysmy cos takiego:
```rust
struct Ctx{
	line,
	cursor_pos,
	pwd,
}
```
# Techstack
* async crate: tokyo
* terminal crate: crossterm
# Proponowany Workflow
1. Szybko zrobić ogólny workflow (bash -> daemon -> tokenizer -> orchestrator -> engine(nawet nie musi na początku być wybitny, wystarczy żeby sortował i nie dawał powtórek) -> renderer)
2. Podzielić się prowiderami i ulepszyć engine aby fajnie tierował sugestie