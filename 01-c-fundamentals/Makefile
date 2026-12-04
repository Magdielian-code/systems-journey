CC = gcc
CFLAGS = -Wall -Wextra -std=c11 -g
TARGET = app
SRCS = main.c

# Default target: builds the binary
all: $(TARGET)

$(TARGET): $(SRCS)
	$(CC) $(CFLAGS) $(SRCS) -o $(TARGET)

# Build and run the program
run: $(TARGET)
	./$(TARGET)

# Build and run with Valgrind memory checker
valgrind: $(TARGET)
	valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./$(TARGET)

# Remove compiled binaries
clean:
	rm -f $(TARGET) *.o vgcore.*

.PHONY: all run valgrind clean
