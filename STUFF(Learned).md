So here i will just write whatever i learned basically for linked list till now\
in this fraction of code i have done node creation,new node link how to link it 
//first structure of node
Struct Node{
int data;
Node* next;
}
Node* head;
head=NULL;//Empty list
//now creating a node(think of malloc and write c++ thingy)
Node* temp=new Node();
*temp.data=2;
*temp.next=NULL;
head=temp;
//Now creating the second node
Node* temp=new node();
*temp.data=3;
*temp.next=NULL;
//so now we want to link thius node to the current list last node tail right ?
//so vbascially we have to connect the last node tail to the new node head
//for that we will do travrsing
Node* temp1=head;
while(*temp1.next1!=NULL){
temp1=*temp1.next;
}
//now *temp1.next has the last node tail
//and we just have to nlink it to the new node head so here we go!!!
*temp1.next=temp;

