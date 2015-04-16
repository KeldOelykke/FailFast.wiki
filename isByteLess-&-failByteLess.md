[ByteLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		byte valueA = 123;
		byte valueB = 124;
		try
		{
			if(checker.isByteLess(this, valueA, valueB))
			{
				failer.failByteLess(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		byte valueA = 123;
		byte valueB = 124;
		try
		{
			if(checker.isByteLess(this, valueA, valueB))
			{
				failer.failByteLess(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessNoFail() {
		byte valueA = 124;
		byte valueB = 123;
		if(checker.isByteLess(this, valueA, valueB))
		{
			failer.failByteLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteLessTest.testComparableLessFailMessage: Byte 'valueA'(123) is less than Byte 'valueB'(124). Extra info goes here.*

*ByteLessTest.testComparableLessFailNoMessage: Byte 'valueA'(123) is less than Byte 'valueB'(124).*
