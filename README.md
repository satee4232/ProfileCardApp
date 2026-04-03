# ProfileCardApp

import { Image, StyleSheet, Text, TouchableOpacity, View } from 'react-native';

export default function Index() {
  return (
    <View style={styles.container}>
      
      <View style={styles.card}>
        
        <Image 
          source={{ uri: 'https://i.pravatar.cc/150?img=3' }} 
          style={styles.image}
        />

        <Text style={styles.name}>Sateesh Kumar</Text>
        <Text style={styles.role}>Software Engineer</Text>

        <View style={styles.buttonContainer}>
          <TouchableOpacity style={styles.followBtn}>
            <Text style={styles.btnText}>Follow</Text>
          </TouchableOpacity>

          <TouchableOpacity style={styles.messageBtn}>
            <Text style={styles.btnText}>Message</Text>
          </TouchableOpacity>
        </View>

      </View>

    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#f2f2f2',
  },

  card: {
    width: 250,
    padding: 20,
    borderRadius: 15,
    backgroundColor: '#fff',
    alignItems: 'center',
    elevation: 5,
  },

  image: {
    width: 100,
    height: 100,
    borderRadius: 50,
    marginBottom: 10,
  },

  name: {
    fontSize: 18,
    fontWeight: 'bold',
  },

  role: {
    fontSize: 14,
    color: 'gray',
    marginBottom: 15,
  },

  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    width: '100%',
  },

  followBtn: {
    backgroundColor: '#4CAF50',
    padding: 10,
    borderRadius: 8,
  },

  messageBtn: {
    backgroundColor: '#2196F3',
    padding: 10,
    borderRadius: 8,
  },

  btnText: {
    color: '#fff',
    fontWeight: 'bold',
  }
});

This is simple ProfileCardApp made using anderiod studio plus vs code 
