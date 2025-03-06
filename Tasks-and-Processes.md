# Task Management in Alpha OS

Task management is a crucial aspect of any operating system, enabling it to handle multiple tasks (processes) concurrently. This document provides a detailed overview of the theory behind multitasking, how task management works, and its implementation in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [Theory of Multitasking](#theory-of-multitasking)
- [Task Management in Alpha OS](#task-management-in-alpha-os)
  - [Task Structure](#task-structure)
  - [Process Structure](#process-structure)
  - [Task Initialization](#task-initialization)
  - [Task Switching](#task-switching)
  - [Task State Saving and Restoring](#task-state-saving-and-restoring)
- [Conclusion](#conclusion)

## Introduction

Multitasking is the capability of an operating system to execute multiple tasks or processes simultaneously. This is achieved by rapidly switching the CPU's focus between different tasks, giving the illusion that they are running concurrently. Effective task management is essential for ensuring that tasks are executed efficiently and that system resources are allocated appropriately.

## Theory of Multitasking

### What is Multitasking?

Multitasking refers to the ability of an operating system to manage the execution of multiple tasks or processes at the same time. This is crucial for modern operating systems, which need to handle various applications and services concurrently.

### Types of Multitasking

1. **Cooperative Multitasking**: In this approach, tasks voluntarily yield control of the CPU to allow other tasks to run. This requires tasks to be well-behaved and cooperative, as a misbehaving task can monopolize the CPU.
2. **Preemptive Multitasking**: In this approach, the operating system forcibly switches between tasks at regular intervals or based on certain conditions. This ensures that all tasks get a fair share of CPU time and that no single task can monopolize the CPU.

### Task Switching

Task switching is the process of saving the state of the currently running task and loading the state of the next task to be executed. This involves saving the CPU registers, program counter, stack pointer, and other critical information.

### Task State Segment (TSS)

The Task State Segment (TSS) is a data structure used by the CPU to store information about a task. It includes the task's CPU registers, stack pointers, segment selectors, and other critical information. The TSS is used to facilitate hardware task switching, interrupt handling, and privilege level switching.

## Task Management in Alpha OS

Alpha OS implements task management using a combination of data structures and functions. The key components include tasks, processes, and the task switching mechanism.

### Task Structure

The `task` structure represents a task in Alpha OS. It contains information about the task's state, including its CPU registers, page directory, and process.

```c
struct task {
    // The page directory of the task
    struct paging_4gb_chunk *page_directory;

    // The registers of the task when the task is not running
    struct registers registers;

    // The process of the task
    struct process *process;

    // The next task in the linked list
    struct task *next;

    // Previous task in the linked list
    struct task *prev;
};
```

### Process Structure

The `process` structure represents a process in Alpha OS. It contains information about the process, including its ID, filename, main task, memory allocations, and memory pointers.

```c
struct process {
    // The process ID
    uint16_t id;

    char filename[ALPHAOS_MAX_PATH_LENGTH];

    // The main process task
    struct task *task;

    // The memory allocations of the process
    void *allocations[ALPHAOS_MAX_PROGRAM_ALLOCATIONS];

    // The physical pointer to the process memory
    void *ptr;

    // The physical pointer to the stack memory
    void *stack;

    // The size of the data pointed to by "ptr"
    uint32_t size;
};
```

### Task Initialization

Task initialization involves creating a new task, setting up its page directory, and initializing its CPU registers.

```c
int task_init(struct task *task, struct process *process)
{
    memset(task, 0, sizeof(struct task));

    // Map the entire 4GB address space to itself
    task->page_directory = paging_new_4gb(PAGING_IS_PRESENT | PAGING_ACCESS_FROM_ALL);

    if (!task->page_directory) {
        return -EIO;
    }

    task->registers.ip = ALPHAOS_PROGRAM_VIRTUAL_ADDRESS;
    task->registers.ss = USER_DATA_SEGMENT;
    task->registers.cs = USER_CODE_SEGMENT;
    task->registers.esp = ALPHAOS_PROGRAM_VIRTUAL_STACK_ADDRESS_START;

    task->process = process;

    return 0;
}
```

### Task Switching

Task switching involves saving the state of the current task and loading the state of the next task. This is achieved using the `task_switch` function.

```c
int task_switch(struct task *task)
{
    current_task = task;
    paging_switch(task->page_directory);
    return 0;
}
```

### Task State Saving and Restoring

The state of a task is saved and restored using the `task_save_state` and `task_return` functions, respectively.

#### Saving Task State

The `task_save_state` function saves the state of the current task's CPU registers.

```c
void task_save_state(struct task *task, struct interrupt_frame *frame)
{
    task->registers.ip = frame->ip;
    task->registers.cs = frame->cs;
    task->registers.flags = frame->flags;
    task->registers.esp = frame->esp;
    task->registers.ss = frame->ss;
    task->registers.eax = frame->eax;
    task->registers.ebp = frame->ebp;
    task->registers.ebx = frame->ebx;
    task->registers.ecx = frame->ecx;
    task->registers.edi = frame->edi;
    task->registers.edx = frame->edx;
    task->registers.esi = frame->esi;
}
```

#### Restoring Task State

The `task_return` function restores the state of a task's CPU registers.

```c
void task_return(struct registers *regs);
```

### Task List Management

Tasks are managed using a linked list. The `task_head` and `task_tail` pointers keep track of the first and last tasks in the list. The `task_get_next` function retrieves the next task to be executed.

```c
struct task *task_get_next()
{
    if (!current_task->next) {
        return task_head;
    }

    return current_task->next;
}
```

### Task Freeing

The `task_free` function frees the resources allocated to a task, including its page directory.

```c
int task_free(struct task *task)
{
    paging_free_4gb(task->page_directory);
    task_list_remove(task);

    kfree(task);

    return 0;
}
```

## Conclusion

Task management is a fundamental aspect of any operating system, enabling it to handle multiple tasks concurrently. In Alpha OS, task management is implemented using a combination of data structures and functions. The task and process structures store information about tasks and processes, while the task switching mechanism ensures efficient task execution. By understanding the theory and implementation of task management in Alpha OS, developers can gain valuable insights into the inner workings of operating systems.

For more details, refer to the [task.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/task/task.c), [task.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/task/task.h), [process.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/task/process.c), and [process.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/task/process.h) files in the repository.