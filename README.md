#include <stdio.h>

#define MAX_ELEMENTS 15

typedef struct {
    char nodes[MAX_ELEMENTS];
    int numElements;
} TreeArray;

int main() {
    TreeArray tree;

    // Assigning nodes
    tree.nodes[0]  = 'G';  
    tree.nodes[1]  = 'D';
    tree.nodes[2]  = 'I';
    tree.nodes[3]  = 'B';
    tree.nodes[4]  = 'F';
    tree.nodes[5]  = 'H';
    tree.nodes[6]  = 'J';
    tree.nodes[7]  = 'A';
    tree.nodes[8]  = 'C';
    
    // Complete the binary tree (activity b)
    
    tree.nodes[9]  = 'E';  // Left child of F
    tree.nodes[10] = 'K';  // Right child of F
    tree.nodes[11] = 'L';  // Left child of H
    tree.nodes[12] = 'M';  // Right child of H
    tree.nodes[13] = 'N';  // Left child of J
    tree.nodes[14] = 'O';  // Right child of J

    tree.numElements = 15;

    // Display tree array
    printf("Tree stored in array representation:\n");
    for (int i = 0; i < tree.numElements; i++) {
        printf("tree.nodes[%d] = %c\n", i, tree.nodes[i]);
    }

    printf("\nRelationship:\n");
    printf("Left child of node at index i  →  2*i + 1\n");
    printf("Right child of node at index i →  2*i + 2\n");

    return 0;
}
