public class MinHeap {
    private int[] heap;
    private int size;
    private int maxSize;

    public MinHeap(int maxSize) {
        this.maxSize = maxSize;
        this.size = 0;
        this.heap = new int[maxSize + 1];
        this.heap[0] = Integer.MIN_VALUE; // sentinel value to simplify finding parent, left and right child
    }

    private int parent(int pos) {
        return pos / 2;
    }

    private int leftChild(int pos) {
        return 2 * pos;
    }

    private int rightChild(int pos) {
        return 2 * pos + 1;
    }

    private boolean isLeaf(int pos) {
        return pos > size / 2 && pos <= size;
    }

    private void swap(int fpos, int spos) {
        int tmp = heap[fpos];
        heap[fpos] = heap[spos];
        heap[spos] = tmp;
    }

    private void heapify (int pos) {
        if (isLeaf (pos)) {
            return;
        }
        int l = leftChild (pos);
        int r = rightChild (pos);

        if(l <= size && (heap[pos] > heap[l] || (r <= size && heap[pos] > heap[r]))) {
            if (r > size || heap[l] < heap[r]) {
                swap (pos, l);
                heapify (l);
            } else {
                swap (pos, r);
                heapify (r);
            }
        }
    }

    public void insert (int element) {
        if (size >= maxSize) {
            // heap full
            return;
        }

        heap[++size] = element;
        int current = size;
        
        while(heap[current] < heap[parent(current)]) {
            swap(current, parent(current));
            current = parent(current);
        } 
    }

    public int remove() {
        // remove and return min
        int popped = heap[1];
        heap[1] = heap[size--];
        heapify(1);
        return popped;
    }

    public void print() {
        for(int i = 1; i <= size / 2; i++) {
            // parent: heap[i] + " left child: " + heap[2 * i] + " right child: " + heap[2 * i + 1]
        }
    }
}