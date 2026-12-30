# music-playlist-application
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef struct Node {
 char title[40], artist[30];
 struct Node *prev, *next;
} Node;
Node *head = NULL, *cur = NULL;
int size = 0;
Node *make(const char *t, const char *a) {
 Node *n = malloc(sizeof(Node));
 snprintf(n->title, sizeof n->title, "%s", t);
 snprintf(n->artist, sizeof n->artist, "%s", a);
 n->prev = n->next = n; /* lone node points to itself */
 return n;
}
void link_between(Node *n, Node *a, Node *b) {
 n->prev = a; n->next = b;
 a->next = n; b->prev = n;
}
void add_last(Node *n) {
 if (!head) head = cur = n;
 else link_between(n, head->prev, head);
 size++;
}
void add_first(Node *n) {
 add_last(n);
 head = n;
}
void insert_after_current(Node *n) {
 if (!cur) head = cur = n;
 else link_between(n, cur, cur->next);
 size++;
}
void remove_current(void) {
 Node *g = cur;
 if (!g) return;
 if (size == 1) head = cur = NULL;
 else {
 g->prev->next = g->next;
 g->next->prev = g->prev;
 if (head == g) head = g->next;
 cur = g->next;
 }
 printf("Removed: %s\n", g->title);
 free(g);
 size--;
}
void next_song(void) {
 if (!cur) return;
 if (size > 1 && cur == head->prev) printf("(wrapped to first)\n");
 cur = cur->next;
}
void prev_song(void) {
if (!cur) return;
 if (size > 1 && cur == head) printf("(wrapped to last)\n");
 cur = cur->prev;
}
void show(void) {
 if (!head) { printf("Playlist is empty\n"); return; }
 Node *n = head;
 int i = 1;
 do { /* stop when back at head */
 printf("%c %d. %s - %s\n", n == cur ? '*' : ' ', i++, n->title, n->artist);
 n = n->next;
 } while (n != head);
}
Node *read_song(void) {
 char t[40], a[30];
 printf("Title: "); fgets(t, sizeof t, stdin); t[strcspn(t, "\n")] = 0;
 printf("Artist: "); fgets(a, sizeof a, stdin); a[strcspn(a, "\n")] = 0;
 return make(t, a);
}
int main(void) {
 char line[16];
 add_last(make("Midnight Tram", "Paper Lanterns"));
 add_last(make("Salt and Static", "Vera Okonkwo"));
 add_last(make("Orbit Cafe", "The Slow Comets"));
 printf("1 add end 2 add start 3 insert after current\n"
 "4 next 5 prev 6 remove 7 show 0 exit\n");
 for (;;) {
 printf("> ");
 if (!fgets(line, sizeof line, stdin)) break;
 switch (atoi(line)) {
 case 1: add_last(read_song()); break;
 case 2: add_first(read_song()); break;
 case 3: insert_after_current(read_song()); break;
 case 4: next_song(); show(); break;
 case 5: prev_song(); show(); break;
 case 6: remove_current(); show(); break;
 case 7: show(); break;
 case 0: return 0;
 }
 }
 return 0;
}
