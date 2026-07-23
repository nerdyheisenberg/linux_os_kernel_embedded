# Chapter 23: Kernel Data Structures

---

## 23.1 Linked Lists (list_head)

The kernel uses **intrusive linked lists** — the list node is embedded inside your data structure:

```c
#include <linux/list.h>

struct student {
    char name[64];
    int grade;
    struct list_head list;  // Embedded list node — NOT a pointer to data!
};

// Create the list head
LIST_HEAD(student_list);  // Static initialization

// Add elements
struct student *s = kmalloc(sizeof(*s), GFP_KERNEL);
strcpy(s->name, "Alice");
s->grade = 95;
list_add_tail(&s->list, &student_list);  // Add to end

// Iterate over all elements
struct student *entry;
list_for_each_entry(entry, &student_list, list) {
    pr_info("Student: %s, Grade: %d\n", entry->name, entry->grade);
}

// Safe iteration (allows deletion during iteration)
struct student *tmp;
list_for_each_entry_safe(entry, tmp, &student_list, list) {
    if (entry->grade < 60) {
        list_del(&entry->list);
        kfree(entry);
    }
}

// Check if list is empty
if (list_empty(&student_list))
    pr_info("No students!\n");
```

## 23.2 Red-Black Trees (rbtree)

Used by CFS scheduler (tasks sorted by vruntime), memory management (VMAs), and more:

```c
#include <linux/rbtree.h>

struct my_node {
    struct rb_node rb;    // Embedded RB-tree node
    int key;
    char data[32];
};

struct rb_root my_tree = RB_ROOT;

// Insert (you write the comparison logic)
int rb_insert(struct rb_root *root, struct my_node *new)
{
    struct rb_node **link = &root->rb_node, *parent = NULL;
    while (*link) {
        parent = *link;
        struct my_node *entry = rb_entry(parent, struct my_node, rb);
        if (new->key < entry->key)
            link = &(*link)->rb_left;
        else if (new->key > entry->key)
            link = &(*link)->rb_right;
        else
            return -EEXIST;  // Duplicate
    }
    rb_link_node(&new->rb, parent, link);
    rb_insert_color(&new->rb, root);
    return 0;
}

// Search
struct my_node *rb_search(struct rb_root *root, int key)
{
    struct rb_node *node = root->rb_node;
    while (node) {
        struct my_node *entry = rb_entry(node, struct my_node, rb);
        if (key < entry->key)      node = node->rb_left;
        else if (key > entry->key) node = node->rb_right;
        else                       return entry;
    }
    return NULL;
}
```

## 23.3 Hash Tables

```c
#include <linux/hashtable.h>

DEFINE_HASHTABLE(my_ht, 10);  // 2^10 = 1024 buckets

struct my_entry {
    int key;
    char data[64];
    struct hlist_node hash;
};

// Add
struct my_entry *e = kmalloc(sizeof(*e), GFP_KERNEL);
e->key = 42;
hash_add(my_ht, &e->hash, e->key);

// Lookup
struct my_entry *found;
hash_for_each_possible(my_ht, found, hash, 42) {
    if (found->key == 42)
        pr_info("Found: %s\n", found->data);
}

// Delete
hash_del(&e->hash);
kfree(e);
```

## 23.4 Kernel Queues (kfifo)

```c
#include <linux/kfifo.h>

DEFINE_KFIFO(my_fifo, unsigned char, 256);  // 256-byte FIFO

// Enqueue
unsigned char data[] = "Hello";
kfifo_in(&my_fifo, data, sizeof(data));

// Dequeue
unsigned char out[256];
int len = kfifo_out(&my_fifo, out, sizeof(out));

// Check size
pr_info("FIFO: %u used, %u available\n",
        kfifo_len(&my_fifo), kfifo_avail(&my_fifo));
```

## 23.5 Exercises

1. Write a kernel module that creates a linked list of "tasks" with name and priority, sorts them by priority, and prints them via `/proc`.
2. Implement a simple in-kernel key-value store using hash tables, accessible via a `/proc` file.

---

**Next**: [Chapter 24: Kernel Synchronization →](./24_Kernel_Synchronization.md)
