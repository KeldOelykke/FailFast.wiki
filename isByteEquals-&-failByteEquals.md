[ByteEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		byte valueA = 123;
		byte valueB = valueA;
		try
		{
			if(checker.isByteEquals(this, valueA, valueB))
			{
				failer.failByteEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailMessage() {
		byte valueA = 123;
		byte valueB = valueA;
		try
		{
			if(checker.isByteEquals(this, valueA, valueB))
			{
				failer.failByteEquals(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectEqualsNoFail() {
		byte valueA = 124;
		byte valueB = 123;
		if(checker.isByteEquals(this, valueA, valueB))
		{
			failer.failByteEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteEqualsTest.testObjectEqualsFailNoMessage: Byte 'valueA'(123) is equal to Byte 'valueB'(123).*

*ByteEqualsTest.testObjectEqualsFailMessage: Byte 'valueA'(123) is equal to Byte 'valueB'(123). Extra info goes here.*

