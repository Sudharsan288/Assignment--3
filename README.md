public class GenericMinFinder {

    public static <T extends Comparable<T>> T findMin(T[] arr) {
        if (arr == null || arr.length == 0) {
            return null; 
        }

        T min = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i].compareTo(min) < 0) {
                min = arr[i]; 
            }
        }
        return min;
    }

    
    public static void main(String[] args) {
        Integer[] intArr = {10, 3, 25, -5, 7};
        String[] strArr = {"banana", "apple", "cherry", "date"};

        System.out.println("Minimum in Integer Array: " + findMin(intArr));
        System.out.println("Minimum in String Array: " + findMin(strArr));   
    }
}
