# Bubble_Sorting_in_Java
[BubbleSort1.java](https://github.com/user-attachments/files/23779177/BubbleSort1.java)

package easy;
import java.util.Arrays;
import java.util.Scanner;

public class BubbleSort1 {
	  public static void printArray(int arr[],int n) {
		  System.out.println("Sorted array:");
		  for(int i=0;i<n;i++) {
		  System.out.print(arr[i]+" ");
	  } 
		  System.out.println();
	  }
	  //bubble sort 
	  //time complexity=o(n^2)
	public static void main(String[] args){//n-1 times
		Scanner sc = new Scanner(System.in);
	
		System.out.println("enter size of array:");
		int n=sc.nextInt();
		
		int[] arr=new int[n];
		System.out.println("enter elements to sort: ");
		for(int i=0;i<n;i++) {
			arr[i]=sc.nextInt();
		}
		
		for(int i=0;i<arr.length-1;i++) {
			for(int j=0;j<arr.length-i-1;j++) {
				//actual indexing is with j
				if(arr[j]>arr[j+1]) {
					int temp=arr[j];
					arr[j]=arr[j+1];
					arr[j+1]=temp;
				}
			}
		}
		printArray(arr,n);
	}
}
