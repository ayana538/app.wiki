main.go
package main
import (
  "log"
  "net/http"
)

func home(w http .ResponseWriter, t *httl.Request) {
w.Write([]byte("Привет из ..."))
func createSnippet(w http.ResponseWriter, r *http.Request) {
w.Write([]byte("Отображения заметки..."))

}

func createSnippet(w http.ResponseWriter, r *http.Request) {
w.Write([]byte(" Форма для создание новой заметки..."))

}

func main() {


mux := http.NewServeMux()
mux.HandleFunc("/", home)
mux.HandleFunc("/snippet", showSnippet)
mux.HandleFunc("/snippet/create", createSnippet)

log.Prinitin("Запуск веб-сервера на http://127.0.0.1:4000")
err :=http/ListenAndServe(":4000", mux)
log.Fatal(err)
)
[extensions.json](https://github.com/ayana538/app/files/15433933/extensions.json)
