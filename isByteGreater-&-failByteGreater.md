[ByteGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		byte valueA = 125;
		byte valueB = 124;
		try
		{
			if(checker.isByteGreater(this, valueA, valueB))
			{
				failer.failByteGreater(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		byte valueA = 125;
		byte valueB = 124;
		try
		{
			if(checker.isByteGreater(this, valueA, valueB))
			{
				failer.failByteGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		byte valueA = 122;
		byte valueB = 123;
		if(checker.isByteGreater(this, valueA, valueB))
		{
			failer.failByteGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteGreaterTest.testComparableGreaterFailMessage: Byte 'valueA'(125) is greater than Byte 'valueB'(124). Extra info goes here.*

*ByteGreaterTest.testComparableGreaterFailNoMessage: Byte 'valueA'(125) is greater than Byte 'valueB'(124).*
