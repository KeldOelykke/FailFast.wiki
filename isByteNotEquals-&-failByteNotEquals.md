[ByteNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		byte valueA = 123;
		byte valueB = 124;
		try
		{
			if(checker.isByteNotEquals(this, valueA, valueB))
			{
				failer.failByteNotEquals(this, "valueA", "valueB");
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
	public void testObjectNotEqualsFailMessage() {
		byte valueA = 124;
		byte valueB = 123;
		try
		{
			if(checker.isByteNotEquals(this, valueA, valueB))
			{
				failer.failByteNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectNotEqualsNoFail() {
		byte valueA = 124;
		byte valueB = valueA;
		if(checker.isByteNotEquals(this, valueA, valueB))
		{
			failer.failByteNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*ByteNotEqualsTest.testObjectNotEqualsFailNoMessage: Byte 'valueA'(123) is NOT equal to Byte 'valueB'(124).*

*ByteNotEqualsTest.testObjectNotEqualsFailMessage: Byte 'valueA'(124) is NOT equal to Byte 'valueB'(123). Extra info goes here.*
